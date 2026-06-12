# Research: sources/linux/arch/csky/kernel/signal.c

## Purpose
This implementation file provides the signal.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `restore_fpu_state`, `save_fpu_state`, `restore_sigcontext`, `SYSCALL_DEFINE0`, and `setup_sigcontext` and the file uses local macros such as `restore_fpu_state`, and `save_fpu_state` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `restore_fpu_state`, `save_fpu_state`, `restore_sigcontext`, `SYSCALL_DEFINE0`, `setup_sigcontext`, `setup_rt_frame`, `handle_signal`, `do_signal`, and `do_notify_resume`. Important types or declarations: `struct sigcontext`, `struct user_fp`, `struct rt_sigframe`, `struct defined`, `struct siginfo`, `struct ucontext`, `struct pt_regs`, and `struct ksignal`. Important constants/macros: `restore_fpu_state`, and `save_fpu_state`. Direct dependencies exposed in the file include `linux/signal.h`, `linux/uaccess.h`, `linux/syscalls.h`, `linux/resume_user_mode.h`, `asm/traps.h`, `asm/ucontext.h`, `asm/vdso.h`, `abi/regdef.h`, and `abi/fpu.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `restore_fpu_state`, `save_fpu_state`, `restore_sigcontext`, `SYSCALL_DEFINE0`, and `setup_sigcontext` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/signal.h`, `linux/uaccess.h`, `linux/syscalls.h`, `linux/resume_user_mode.h`, `asm/traps.h`, `asm/ucontext.h`, `asm/vdso.h`, `abi/regdef.h`, and `abi/fpu.h`. Conditional behavior is gated by `CONFIG_CPU_HAS_FPU`.

## Integration Points
`sources/linux/arch/csky/kernel/signal.c` integrates upward with generic kernel subsystems through exported routines such as `restore_fpu_state`, `save_fpu_state`, `restore_sigcontext`, `SYSCALL_DEFINE0`, `setup_sigcontext`, and `setup_rt_frame` and downward with architecture support from `linux/signal.h`, `linux/uaccess.h`, `linux/syscalls.h`, `linux/resume_user_mode.h`, `asm/traps.h`, and `asm/ucontext.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_HAS_FPU` can hide build or runtime regressions in less common configurations. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_HAS_FPU`.
