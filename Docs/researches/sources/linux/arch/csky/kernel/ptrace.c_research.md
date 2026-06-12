# Research: sources/linux/arch/csky/kernel/ptrace.c

## Purpose
This implementation file provides the ptrace.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `singlestep_disable`, `singlestep_enable`, `user_enable_single_step`, `user_disable_single_step`, and `gpr_get` and the file uses local macros such as `CREATE_TRACE_POINTS`, `TRACE_MODE_SI`, `TRACE_MODE_RUN`, and `TRACE_MODE_MASK` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `singlestep_disable`, `singlestep_enable`, `user_enable_single_step`, `user_disable_single_step`, `gpr_get`, `gpr_set`, `fpr_get`, `fpr_set`, `regs_query_register_offset`, and `regs_within_kernel_stack`. Important types or declarations: `struct task_struct`, `struct pt_regs`, `enum csky_regset`, `struct user_regset`, `struct membuf`, `struct user_fp`, and `struct user_regset_view`. Important constants/macros: `CREATE_TRACE_POINTS`, `TRACE_MODE_SI`, `TRACE_MODE_RUN`, `TRACE_MODE_MASK`, `REG_OFFSET_NAME`, and `REG_OFFSET_END`. Direct dependencies exposed in the file include `linux/audit.h`, `linux/elf.h`, `linux/errno.h`, `linux/kernel.h`, `linux/mm.h`, `linux/ptrace.h`, `linux/regset.h`, `linux/sched.h`, `linux/sched/task_stack.h`, and `linux/signal.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `singlestep_disable`, `singlestep_enable`, `user_enable_single_step`, `user_disable_single_step`, and `gpr_get` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/audit.h`, `linux/elf.h`, `linux/errno.h`, `linux/kernel.h`, `linux/mm.h`, `linux/ptrace.h`, `linux/regset.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/signal.h`, `linux/smp.h`, and `linux/uaccess.h`. Conditional behavior is gated by `CONFIG_CPU_CK860`, `CONFIG_CPU_HAS_FPUV2`, `CONFIG_CPU_HAS_HILO`, and `CONFIG_CPU_HAS_VDSP`.

## Integration Points
`sources/linux/arch/csky/kernel/ptrace.c` integrates upward with generic kernel subsystems through exported routines such as `singlestep_disable`, `singlestep_enable`, `user_enable_single_step`, `user_disable_single_step`, `gpr_get`, and `gpr_set` and downward with architecture support from `linux/audit.h`, `linux/elf.h`, `linux/errno.h`, `linux/kernel.h`, `linux/mm.h`, and `linux/ptrace.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_CK860`, `CONFIG_CPU_HAS_FPUV2`, `CONFIG_CPU_HAS_HILO`, and `CONFIG_CPU_HAS_VDSP` can hide build or runtime regressions in less common configurations. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Important coverage should include configurations gated by `CONFIG_CPU_CK860`, `CONFIG_CPU_HAS_FPUV2`, `CONFIG_CPU_HAS_HILO`, and `CONFIG_CPU_HAS_VDSP`.
