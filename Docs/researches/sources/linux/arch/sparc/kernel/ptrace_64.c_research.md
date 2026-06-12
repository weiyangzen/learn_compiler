# Research: sources/linux/arch/sparc/kernel/ptrace_64.c

## Purpose
This file implements the SPARC64 ptrace backend, including native 64-bit and compat 32-bit regset views, cache-flush handling for traced writes, compat ptrace request translation, syscall tracing hooks, and helper APIs for register-offset lookup and kernel-stack inspection.

## Important APIs/Data Structures
- Register metadata: `struct pt_regs_offset` and `regoffset_table`.
- Cache coherence helper: `flush_ptrace_access()`.
- Target-memory helpers: `get_from_target()`, `set_to_target()`.
- Native regset handlers: `genregs64_*`, `fpregs64_*`, `getregs64_*`, `setregs64_*`.
- Compat regset handlers under `CONFIG_COMPAT`: `genregs32_*`, `fpregs32_*`, `getregs_*`, `setregs_*`.
- User-facing entrypoints: `task_user_regset_view()`, `compat_arch_ptrace()`, `arch_ptrace()`, `syscall_trace_enter()`, `syscall_trace_leave()`, `regs_query_register_offset()`, `regs_get_kernel_stack_nth()`.

## Control Flow
`flush_ptrace_access()` is called after ptrace page access and handles D-cache alias invalidation and pre-cheetah I-cache flushing when a traced write may create stale instruction state. Regset getters and setters flush user windows for current tasks, then serialize or patch native or compat register layouts while only permitting safe subsets of `%tstate` or PSR fields to change. FP regsets save and clear live FPU state for current tasks before exposing `fpregs`, `xfsr`, `gsr`, and `fprs`. `task_user_regset_view()` picks the compat or native regset view based on `TIF_32BIT`. `compat_arch_ptrace()` and `arch_ptrace()` map legacy ptrace requests onto regset copies and memory access helpers. `syscall_trace_enter()` and `syscall_trace_leave()` integrate strict seccomp, NOHZ context tracking, audit hooks, tracepoints, and ptrace syscall stops around the SPARC syscall path. The register-offset helpers support generic stack/register introspection facilities.

## Dependencies
- Generic ptrace, regset, seccomp, audit, and tracepoint infrastructure.
- SPARC MMU/cache details such as aliasing behavior, ASIs, FPRS, and `STACK_BIAS`.
- `process_64.c` register-window/FPU conventions and low-level syscall trap plumbing.

## Integration Points
This file is the debugger-facing view of SPARC64 task state. `process_64.c` and signal code maintain the underlying register/FPU/window structures it exposes. The generic tracing and audit subsystems hook through `syscall_trace_enter/leave()`, and generic kernel register APIs can query offsets via `regs_query_register_offset()`.

## Risks
The backend must keep three representations consistent: native 64-bit, compat 32-bit on sparc64, and legacy ptrace request layouts. Cache-flush correctness after traced writes is architecture-specific and brittle. There is also an unusual-looking compat write loop that increments both pointer and loop state manually, making maintenance error-prone even if it currently matches the intended access pattern.

## Test/Build Signals
Build signals include `CONFIG_COMPAT`, tracepoint creation, and exported `flush_ptrace_access()`. Runtime signals are correct debugger behavior for native and compat tasks, accurate syscall tracing under ptrace and audit, and valid register-name lookup results from `regs_query_register_offset()`.
