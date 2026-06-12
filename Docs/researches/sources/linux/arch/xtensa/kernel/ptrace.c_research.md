# Research: sources/linux/arch/xtensa/kernel/ptrace.c

## Purpose
- Implements Xtensa ptrace, regset export/import, single-step flagging, hardware-breakpoint ptrace controls, and syscall trace hooks.

## Important APIs/Data Structures
- Regset handlers `gpr_get()`, `gpr_set()`, `tie_get()`, `tie_set()`, `task_user_regset_view()`, and the `xtensa_regsets[]` definition.
- Classic ptrace helpers `ptrace_getregs()`, `ptrace_setregs()`, `ptrace_peekusr()`, `ptrace_pokeusr()`, and `arch_ptrace()`.
- Hardware-breakpoint ptrace support `ptrace_gethbpregs()` / `ptrace_sethbpregs()` and syscall hooks `do_syscall_trace_enter()` / `do_syscall_trace_leave()`.

## Control Flow
- Regset export rotates Xtensa windowed register state into the flat user ABI layout, while regset import validates window-base values and rebuilds `wmask` when the user changes window state.
- TIE and coprocessor regset paths flush live coprocessor state to memory before exposing it and release or overwrite it safely on writeback.
- Ptrace hardware-breakpoint operations encode instruction versus data breakpoint selection into the low bit of the requested address and create or modify perf-backed user breakpoints as needed.
- Syscall-enter tracing handles `NO_SYSCALL`, ptrace entry stops, seccomp rejection, audit entry, and tracepoints; syscall-exit tracing reports audit, tracepoint, and optional single-step exits.

## Dependencies
- Depends on ptrace core, regset helpers, seccomp, audit, perf hw-breakpoints, Xtensa coprocessor management, and register-window ABI constants.

## Integration Points
- Bridges generic Linux ptrace, seccomp, audit, and tracepoints into the Xtensa saved-register model and debug hardware.

## Risks
- Register-window translation is architecture-specific and easy to get subtly wrong.
- The syscall-tracing path sits directly on the syscall entry/exit critical path, so mistakes can desynchronize seccomp, audit, or ptrace semantics without crashing immediately.

## Test/Build Signals
- Build signal is successful ptrace, regset, and hw-breakpoint compilation.
- Runtime signals are correct debugger register views, working syscall tracing and seccomp enforcement, and reliable user breakpoint delivery.
