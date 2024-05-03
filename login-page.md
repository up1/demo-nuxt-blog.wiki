# Login page

## 1. Login page => /pages/login.vue
```
<template>
  <div>
    <Head>
      <title>Login</title>
    </Head>

    <MyContainer>
      <div class="w-full md:w-1/2 md:mx-auto">
        <h1 class="text-center text-4xl font-medium mb-2">Sign in</h1>
        <p class="text-center mb-6">
          <NuxtLink
            href="/user/register"
            class="text-custom-green no-underline hover:text-green-600 hover:underline"
          >
            Need an account?
          </NuxtLink>
        </p>
        <LoginForm />
      </div>
      <div class="my-4"></div>
    </MyContainer>
  </div>
</template>
```

## 2. LoginForm component => /components/LoginForm.vue
```
<script setup lang="ts">
import * as zod from 'zod';
import { useField, useForm } from 'vee-validate';
import { toTypedSchema } from '@vee-validate/zod';

const isSubmitting = ref(false);

const validationSchema = toTypedSchema(
    zod.object({
        email: zod
            .string()
            .min(1, 'This is required')
            .email({ message: 'Must be a valid email' }),
        password: zod
            .string()
            .min(1, 'This is required')
            .min(6, { message: 'Too short' }),
    })
);

const { handleSubmit, errors } = useForm({
    validationSchema,
});

const { value: email } = useField('email');
const { value: password } = useField('password');

const onSubmit = handleSubmit(async (values) => {
    isSubmitting.value = true;

    try {
        // Call Login api
        // Keep logged in user in auth store
        // Redirect to home page
        await navigateTo('/');
    } catch (error) {
        alert(error);
    } finally {
        isSubmitting.value = false;
    }
});
</script>

<template>
    <form @submit="onSubmit">
        <fieldset class="space-y-4">
            <div class="form-group" :class="{ 'opacity-50 pointer-events-none': isSubmitting }">
                <input v-model="email" name="email" type="email" placeholder="Email"
                    class="w-full px-6 py-3 text-base leading-5 text-gray-600 bg-white border border-gray-300 rounded-md" />
                <span class="text-red-500">{{ errors.email }}</span>
            </div>
            <div class="form-group">
                <input v-model="password" name="password" type="password" placeholder="Password"
                    class="w-full px-6 py-3 text-base leading-5 text-gray-600 bg-white border border-gray-300 rounded-md" />
                <span class="text-red-500">{{ errors.password }}</span>
            </div>
            <button :disabled="isSubmitting"
                class="float-right px-6 py-3 text-base text-white bg-custom-green border border-custom-green rounded-md hover:bg-green-600"
                :class="{ 'bg-gray-300 cursor-not-allowed': isSubmitting }">
                Sign in
            </button>
        </fieldset>
    </form>
</template>
```

## 3. State management with Pinia

### File `nuxt.config.ts`
```
// https://nuxt.com/docs/api/configuration/nuxt-config
export default defineNuxtConfig({
  devtools: { enabled: true },
  typescript: { strict: true },
  modules: [
    '@nuxtjs/tailwindcss',
    '@pinia/nuxt',
    '@pinia-plugin-persistedstate/nuxt',
  ],
  css: ['~/assets/css/global.css'],
})
```

### File /stores/auth.ts
```
import { defineStore } from 'pinia';
import type { User } from '@/types';

type authState = {
    currentUser: User | undefined;
};

const defaultState: authState = {
    currentUser: undefined,
};

export const authStore = defineStore({
    id: 'auth',
    state: () => defaultState,
    getters: {
        isAuthenticated: (state) => state.currentUser !== undefined,
        jwtToken: (state) => state.currentUser?.token,
    },
    actions: {
        signIn(user: User) {
            this.currentUser = user;
        },
        signOut() {
            this.currentUser = undefined;
        },
    },
    persist: true,
});
```

### File `/types/index.ts`
```
import type { components } from '~/openapi.gen';
export type Blog = components['schemas']['Blog'];
export type User = components['schemas']['User'];
```

### File `/components/LoginForm.vue`
```
<script setup lang="ts">
import * as zod from 'zod';
import { useField, useForm } from 'vee-validate';
import { toTypedSchema } from '@vee-validate/zod';

const isSubmitting = ref(false);

const validationSchema = toTypedSchema(
    zod.object({
        email: zod
            .string()
            .min(1, 'This is required')
            .email({ message: 'Must be a valid email' }),
        password: zod
            .string()
            .min(1, 'This is required')
            .min(6, { message: 'Too short' }),
    })
);

const { handleSubmit, errors } = useForm({
    validationSchema,
});

const { value: email } = useField('email');
const { value: password } = useField('password');

import { login } from '~/lib/api/auth';
import { authStore } from '~/stores/auth';

const onSubmit = handleSubmit(async (values) => {
    isSubmitting.value = true;

    try {
        // Call Login api
        const response = await login({
            email: values.email,
            password: values.password,
        });
        console.log(response);
        // Keep logged in user in auth store
        const auth = authStore();
        auth.signIn(response.user);
        // Redirect to home page
        await navigateTo('/');
    } catch (error) {
        alert(error);
    } finally {
        isSubmitting.value = false;
    }
});
</script>

<template>
    <form @submit="onSubmit">
        <fieldset class="space-y-4">
            <div class="form-group" :class="{ 'opacity-50 pointer-events-none': isSubmitting }">
                <input v-model="email" name="email" type="email" placeholder="Email"
                    class="w-full px-6 py-3 text-base leading-5 text-gray-600 bg-white border border-gray-300 rounded-md" />
                <span class="text-red-500">{{ errors.email }}</span>
            </div>
            <div class="form-group">
                <input v-model="password" name="password" type="password" placeholder="Password"
                    class="w-full px-6 py-3 text-base leading-5 text-gray-600 bg-white border border-gray-300 rounded-md" />
                <span class="text-red-500">{{ errors.password }}</span>
            </div>
            <button :disabled="isSubmitting"
                class="float-right px-6 py-3 text-base text-white bg-custom-green border border-custom-green rounded-md hover:bg-green-600"
                :class="{ 'bg-gray-300 cursor-not-allowed': isSubmitting }">
                Sign in
            </button>
        </fieldset>
    </form>
</template>
```