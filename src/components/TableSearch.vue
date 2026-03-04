<template>
    <el-form :model="formData">
        <template v-for="item in props.formItem" :key="item.prop">
            <el-form-item :label="item.label" :prop="item.prop">
                <component v-model="formData[item.prop]" :is="isComp(item.comp)" :placeholder="item.placeholder">
                    <template v-if="item.comp === 'select'">
                        <el-option label="全部" value=""></el-option>
                        <el-option
                            v-for="opt in item.options"
                            :key="opt.value"
                            :label="opt.label"
                            :value="opt.value"
                        />
                    </template>
                </component>
            </el-form-item>
        </template>
    </el-form>
</template>

<script setup lang="ts">
import { reactive } from 'vue'

interface Option {
    label: string
    value: string | number
}

interface FormItem {
    prop: string
    label: string
    comp: 'input' | 'select'
    placeholder: string
    options?: Option[]
}

interface FormData {
    [key: string]: string | number | boolean
}

const props = defineProps<{
    formItem: FormItem[]
}>()

const formData = reactive<FormData>({})

const isComp = (comp: 'input' | 'select'): string => {
    const compMap: Record<'input' | 'select', string> = {
        input: 'el-input',
        select: 'el-select'
    }
    return compMap[comp]
}
</script>

<style scoped lang="scss">

</style>