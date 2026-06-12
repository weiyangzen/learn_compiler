# Research: sources/linux/arch/sparc/kernel/ptrace_32.c

## Purpose
This file implements the SPARC32 ptrace backend. It exposes register and FP register sets to debuggers, handles legacy SPARC ptrace requests, and plugs syscall-entry/exit tracing into the ptrace core.

## Important APIs/Data Structures
- Register-set backends: `genregs32_get/set()`, `fpregs32_get/set()`, `getregs_get/set()`, `getfpregs_get/setfpregs_set()`.
- Memory-window helpers: `regwindow32_get()` and `regwindow32_set()`.
- Regset views: `sparc32_regsets`, `ptrace32_regsets`, `ptrace32_view`, `user_sparc32_view`.
- Entry points: `task_user_regset_view()`, `arch_ptrace()`, `syscall_trace()`.
- Local `struct fps` describing the legacy floating-point layout for PTRACE_GETFPREGS/SETFPREGS.

## Control Flow
The regset helpers use `target->thread.kregs` as the canonical register source. General-register getters first flush user windows for the current task, then serialize globals/outs, fetch the stacked register window from user memory, and append PSR/PC/NPC/Y. Setters reverse the operation while limiting writable PSR bits to condition codes and syscall state. FP getters and setters expose saved thread FPU state rather than forcing live save/restore, though commented-out code shows historical intent. `arch_ptrace()` switches on legacy SPARC ptrace requests, routing register requests through regset helpers, memory requests through `ptrace_readdata()`/`ptrace_writedata()`, and everything else through `ptrace_request()` after translating `PTRACE_SPARC_DETACH`. `syscall_trace()` emits ptrace syscall-entry or syscall-exit notifications when `TIF_SYSCALL_TRACE` is set.

## Dependencies
- Generic ptrace/regset infrastructure.
- SPARC window and PSR definitions from `kernel.h` and `asm` headers.
- `flush_user_windows()` and access-process-vm helpers for off-task register-window reads/writes.

## Integration Points
Signal restart and debugger interaction depend on the exact register exposure defined here. `process_32.c` maintains the register-window and FPU state that this file surfaces. The syscall trap path calls `syscall_trace()` so user-space debuggers can observe syscalls.

## Risks
The file depends on user-memory register windows being readable and writable at the addresses stored in `%i6`. Debugger writes are deliberately constrained for PSR fields, but a wrong window address or partial access can still produce confusing failures. The FPU path exposes saved state only; if live-save assumptions change, debugger-visible FP state can become stale.

## Test/Build Signals
There are no direct tests. Build signals include successful regset registration and linkage against generic ptrace helpers. Runtime signals are working `PTRACE_GETREGS`, `PTRACE_SETREGS`, `PTRACE_GETFPREGS`, `PTRACE_SETFPREGS`, and syscall-stop behavior in SPARC32 debugging sessions.
