# Research: sources/linux/arch/mips/kernel/ptrace.c

## Purpose
This file implements native MIPS ptrace and regset support. It exposes general registers, FPU/MSA/DSP state, watch registers, and syscall-entry/exit trace hooks to debuggers, seccomp, audit, and tracepoints.

## Important APIs/data structures
- Traditional ptrace helpers: `ptrace_getregs`, `ptrace_setregs`, `ptrace_getfpregs`, `ptrace_setfpregs`, `ptrace_get_watch_regs`, `ptrace_set_watch_regs`, `arch_ptrace`.
- Regset helpers: `gpr32_get/set`, `gpr64_get/set`, `fpr_get/set`, `msa_get/set`, `dsp32_get/set`, `dsp64_get/set`, `fp_mode_get/set`.
- Selection structures: `enum mips_regset`, `struct pt_regs_offset`, `mips_regsets`, `mips64_regsets`, and the various `user_regset_view` instances.
- Syscall tracing hooks: `syscall_trace_enter` and `syscall_trace_leave`.

## Control flow
`arch_ptrace()` dispatches classic ptrace requests, routing raw memory access to generic helpers and architecture register requests to MIPS-specific handlers. Regset access is split by ABI width and optional feature blocks, with helpers copying to or from `task_pt_regs`, `thread.fpu`, `thread.dsp`, and watch register shadow state. `task_user_regset_view()` selects the exposed register layout based on task ABI flags. On syscall entry/exit, the assembly syscall stubs call `syscall_trace_enter/leave()`, which coordinate ptrace stop points, seccomp, audit, and syscall tracepoints.

## Dependencies
This file depends on generic ptrace/regset infrastructure, MIPS trap-frame and thread-state layouts, audit and seccomp subsystems, FPU/MSA/DSP helpers, and tracepoint definitions from `trace/events/syscalls.h`.

## Integration points
It is the main architecture hook used by debuggers, core dump regset export, seccomp, audit, and syscall tracing. The assembly syscall handlers in the `scall*.S` files rely on the exported trace entry/leave functions.

## Risks
The file is ABI-dense: 32-bit, n32, and 64-bit tasks all share parts of the implementation. Any mismatch between thread flags, regset view selection, or signed-extension behavior can break debuggers or core dumps. The code also manipulates live FP/MSA state and watchpoint shadow state, so partial-copy or masking mistakes can produce hard-to-diagnose user-visible corruption.

## Test/build signals
Good signals include successful builds across `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, and DSP/watchpoint combinations. Runtime validation comes from ptrace register reads/writes, core dump regset layout, watchpoint programming, and expected syscall tracing behavior with ptrace, seccomp, audit, and ftrace enabled.
