# Research: sources/linux/arch/sparc/kernel/signal_64.c

## Purpose
This file implements native SPARC64 signal and user-context handling. It supports `getcontext`/`setcontext`, realtime signal delivery and return, syscall restart around signals, user-notify resume handling, and several ABI layout assertions for `siginfo_t`.

## Important APIs/Data Structures
- Context syscalls: `sparc64_set_context()`, `sparc64_get_context()`.
- Signal frame: `struct rt_signal_frame`.
- Return and delivery helpers: `do_rt_sigreturn()`, `get_sigframe()`, `setup_rt_frame()`, `syscall_restart()`, `do_signal()`, `do_notify_resume()`.
- ABI checks: a long sequence of `static_assert()` statements on `siginfo_t`.

## Control Flow
`sparc64_set_context()` validates the user `ucontext`, optionally restores the blocked signal mask, restores integer registers and selected `%tstate` bits, writes `%fp/%i7` into the saved user register window, and conditionally restores FPU state while clearing `TSTATE_PEF`. `sparc64_get_context()` clears the destination context, advances saved PC/NPC past the trapping instruction, serializes the current signal mask and register state, fetches `%fp/%i7` from the current user window, and conditionally writes the saved FPU bundle. `do_rt_sigreturn()` validates the stacked frame, restores integer registers, `%tstate` condition-code/ASI bits, optional FPU and saved-window state, alt-stack state, and blocked mask, then clears the syscall-in-progress marker. `setup_rt_frame()` synchronizes windows, clears live FPU state into thread storage, sizes and validates the frame, copies saved registers, appends optional FPU/window tails, stores alt-stack and mask state, serializes either full `siginfo_t` or minimal signo/code info, and installs handler arguments and restorer state. `do_signal()` chooses between compat delegation and native handling, manages syscall restart semantics using `%g6` as original-argument scratch, and invokes `signal_setup_done()` after frame construction. `do_notify_resume()` wraps resume handling with context-tracking `user_exit()`/`user_enter()`.

## Dependencies
- Generic signal and resume-user-mode infrastructure.
- User-context definitions from `asm/uctx.h`.
- `sigutil.h` helpers and `process_64.c` window/FPU state.
- Compat delegation into `signal32.c` under `CONFIG_COMPAT`.

## Integration Points
`rtrap_64.S` invokes `do_notify_resume()` on user trap return. Userspace context APIs and signal handlers depend on the exact frame and `ucontext` marshalling performed here. The compile-time `siginfo_t` assertions document and enforce the ABI contract shared with userspace headers and the compat signal marshalling code.

## Risks
This file is ABI-critical. It manipulates live `%tstate`, user register windows, FPU bundles, and signal masks directly from userspace memory. Small layout mistakes break libc context functions or signal returns. The delegation split with `signal32.c` also means native and compat restart semantics must remain aligned.

## Test/Build Signals
The `static_assert()` block is a strong build-time signal that the expected `siginfo_t` layout has not drifted. Runtime signals are functioning `getcontext`/`setcontext`, correct realtime signal delivery/return, proper syscall restart behavior, and stable context-tracking transitions through `do_notify_resume()`.
