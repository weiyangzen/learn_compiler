# Research: sources/linux/arch/loongarch/include/asm/fpu.h

## Purpose
Defines the LoongArch-side contract for FPU/LSX/LASX state management. The file comment highlights author: huacai chen <chenhuacai@loongson.cn> copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: kernel_fpu_available, enable_fpu, disable_fpu, clear_fpu_owner
- structs: sigcontext
- functions/hooks: mask_fcsr_x, is_fp_enabled, is_lsx_enabled, is_lasx_enabled, is_simd_enabled, is_fpu_owner, __own_fpu, own_fpu_inatomic, own_fpu, lose_fpu_inatomic

## Control Flow
The header orchestrates ownership of scalar and vector state: callers probe capability bits, lazily enable units, save or restore thread context, and bridge kernel/user register formats during signal and task transitions.

## Dependencies
- includes: <linux/sched.h>, <linux/sched/task_stack.h>, <linux/ptrace.h>, <linux/thread_info.h>, <linux/bitops.h>, <asm/cpu.h>, <asm/cpu-features.h>, <asm/current.h>, <asm/loongarch.h>, <asm/processor.h>, <asm/ptrace.h>
- configuration toggles referenced directly: CONFIG_CPU_HAS_LASX, CONFIG_CPU_HAS_LSX

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_CPU_HAS_LASX, CONFIG_CPU_HAS_LSX. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
