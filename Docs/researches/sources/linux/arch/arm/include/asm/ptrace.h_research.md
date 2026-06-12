# Research: sources/linux/arch/arm/include/asm/ptrace.h

## Purpose
This header defines ARM architecture support for `ptrace`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `profile_pc`, `regs_query_register_offset`, `regs_within_kernel_stack`, `syscall_trace_enter`, `syscall_trace_exit`. Compile-time constants/macros such as `__ASM_ARM_PTRACE_H`, `to_svc_pt_regs`, `user_mode`, `thumb_mode`, `isa_mode`, `processor_mode`, `interrupts_enabled`, `fast_interrupts_enabled`, `instruction_pointer`, `frame_pointer` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `profile_pc`, `regs_query_register_offset`, `regs_within_kernel_stack`, `syscall_trace_enter`, `syscall_trace_exit`; compile-time conditionals `#ifndef __ASM_ARM_PTRACE_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMB`, `#ifndef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef CONFIG_SMP` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
Direct header dependencies are `<uapi/asm/ptrace.h>`, `<linux/bitfield.h>`, `<linux/types.h>`, `<linux/compiler.h>`. Preprocessor conditions `#ifndef __ASM_ARM_PTRACE_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMB`, `#ifndef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef CONFIG_SMP` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `profile_pc`, `regs_query_register_offset`, `regs_within_kernel_stack`, `syscall_trace_enter`, `syscall_trace_exit` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `__ASM_ARM_PTRACE_H`, `to_svc_pt_regs`, `user_mode`, `thumb_mode`, `isa_mode`, `processor_mode`, `interrupts_enabled`, `fast_interrupts_enabled` or `profile_pc`, `regs_query_register_offset`, `regs_within_kernel_stack`, `syscall_trace_enter`, `syscall_trace_exit` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef __ASM_ARM_PTRACE_H`, `#ifndef __ASSEMBLY__`, `#ifdef CONFIG_ARM_THUMB`, `#ifndef CONFIG_CPU_V7M`, `#ifdef CONFIG_THUMB2_KERNEL`, `#ifdef CONFIG_SMP` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `__ASM_ARM_PTRACE_H`, `to_svc_pt_regs`, `user_mode`, `thumb_mode`, `isa_mode`, `processor_mode`, `interrupts_enabled`, `fast_interrupts_enabled` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
