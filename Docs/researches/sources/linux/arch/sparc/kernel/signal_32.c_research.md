# Research: sources/linux/arch/sparc/kernel/signal_32.c

## Purpose
This file implements native SPARC32 signal delivery and signal-return handling. It creates classic and realtime signal frames, preserves FPU and register-window state as needed, restarts interrupted syscalls, and services the legacy `sigstack` syscall.

## Important APIs/Data Structures
- Frame layouts: `struct signal_frame`, `struct rt_signal_frame`.
- Return handlers: `do_sigreturn()`, `do_rt_sigreturn()`.
- Frame builders: `setup_frame()`, `setup_rt_frame()`, `get_sigframe()`.
- Dispatch path: `handle_signal()`, `syscall_restart()`, `do_signal()`, `do_notify_resume()`.
- Legacy stack support: `do_sys_sigstack()`.

## Control Flow
The sigreturn paths first force any pending restart-block syscall to fail with `-EINTR`, synchronize user windows, validate the frame pointer and saved PC/NPC alignment, then restore registers while masking writable PSR bits down to condition codes and FPU enable. They optionally restore saved FPU and register-window state and then replace the blocked-signal mask. Frame setup calculates the required size, accounting for optional `__siginfo_fpu_t` and `__siginfo_rwin_t` tails, verifies alternate-stack limits and alignment, writes the saved trap frame and signal mask, serializes optional FPU/window state through `sigutil_32.c`, copies the current window into the visible stack frame, installs handler arguments, and either uses `sa_restorer` or emits a tiny `sigreturn`/`rt_sigreturn` trampoline followed by `flush_sig_insns()`. `do_signal()` preserves original syscall arguments in `%g6` when needed, fetches the next pending signal, and either restarts or aborts the interrupted syscall before delivering the signal or restoring the saved signal mask. `do_notify_resume()` invokes `do_signal()` and then generic resume-user-mode work.

## Dependencies
- Generic signal core and resume-user-mode support.
- SPARC32 register-window/FPU save helpers from `sigutil.h`.
- Trap-register helpers such as `pt_regs_is_syscall()` and `pt_regs_clear_syscall()`.

## Integration Points
Trap return code in `rtrap_32.S` calls `do_notify_resume()` based on thread flags. `process_32.c` maintains the window and FPU state saved here. Debuggers using ptrace observe the same register semantics that signal save/restore manipulates.

## Risks
Signal delivery on SPARC32 is deeply tied to register-window semantics and to the old SunOS-compatible syscall restart model. Any inconsistency in `%g6` orig-argument preservation, PSR masking, or frame alignment will break signal return or cause wrong syscall restart behavior. The inline return trampolines also rely on correct instruction-cache flushing.

## Test/Build Signals
There are no direct tests. Runtime signals are successful delivery and return of both classic and realtime signals, proper restart behavior for interrupted syscalls, and working legacy `sigstack` behavior. The explicit use of `flush_sig_insns()` is a build/run signal that signal trampolines are generated dynamically.
