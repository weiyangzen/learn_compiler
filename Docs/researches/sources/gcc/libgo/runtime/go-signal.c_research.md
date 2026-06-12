# Research: sources/gcc/libgo/runtime/go-signal.c

## Purpose
This file is the C half of libgo signal handling. It provides the exported `runtime.sigtramp` entrypoint that the OS invokes for installed Go signal handlers, bridges into the Go implementation in `runtime.sigtrampgo`, and exposes small helpers for manipulating `sigaction`, `sigevent`, `siginfo_t`, and `ucontext_t` data from Go code.

## Important APIs/data structures
- `sigtramp(int, siginfo_t *, void *)`: primary C signal trampoline.
- `sigtrampgo(uint32, siginfo_t *, void *)`: Go-side handler invoked after C-side setup.
- `getSigtramp`, `getSigactionHandler`, `setSigactionHandler`, `setSigeventTID`: exported glue used by Go runtime signal setup code.
- `getSiginfoCode`, `getSiginfo`, `dumpregs`: helpers that extract portable-enough fault metadata and register dumps from `siginfo_t`/`ucontext_t`.
- `struct getSiginfoRet`: compact return value containing fault address and recovered PC.
- Split-stack state uses `gp->m->gsignal->stackcontext`, `gp->m->gsignalstack`, and libgcc split-stack helpers such as `__splitstack_getcontext`.

## Control flow
Without split stacks, `sigtramp` immediately forwards to `sigtrampgo`. With split stacks enabled, it first fetches the current `G` via `runtime_g()`, special-cases `nil` and synchronous fault signals (`SIGBUS`, `SIGFPE`, `SIGSEGV`), then validates or reconstructs the active signal-stack context. For asynchronous signals on the alternate signal stack it switches split-stack context to `gsignal`, calls `sigtrampgo`, and restores the interrupted context before returning to the kernel trampoline.

`getSiginfo` first collects `si_addr`, then tries architecture-specific `ucontext_t` fields to recover the interrupted PC. If no direct register mapping is available it falls back to `runtime_callers` and skips its own trampoline frames. `dumpregs` is a platform fan-out of formatted register dumps for crash diagnostics.

## Dependencies
- POSIX signal headers and `ucontext.h`.
- `runtime.h` for `G`, `M`, `runtime_g`, `runtime_printf`, `runtime_throw`, and traceback support.
- Split-stack runtime support when `USING_SPLIT_STACK` is enabled.
- Large architecture/OS conditional matrix for Linux, Solaris, AIX, NetBSD, SPARC, PPC, AArch64, x86, and Alpha.

## Integration points
- Installed by Go runtime signal initialization code as the handler target.
- Supplies C helpers that Go code cannot express directly because unions and opaque C structs are awkward in generated bindings.
- Crash reporting and panic paths rely on `getSiginfo` and `dumpregs`.
- Linux timer/signal delivery code uses `setSigeventTID` to target a thread.

## Risks
- Heavily platform-specific register extraction can silently drift when kernel or libc `ucontext_t` layouts change.
- Split-stack correctness depends on non-Go code not replacing `sigaltstack` or handler flags; the file explicitly throws when foreign code corrupts those assumptions.
- Signal handlers must stay within no-split-stack constraints in fragile states such as `gp == nil`.
- Backtrace fallback in `getSiginfo` is heuristic and may not identify the true faulting PC on all targets.

## Test/build signals
- Build-time feature shape is controlled by `USING_SPLIT_STACK`, `__linux__`, and per-architecture macros.
- The file exports stable symbol names with `__asm__(GOSYM_PREFIX ...)`, indicating direct linkage from Go runtime code.
- There are no local unit tests here; validation is indirect through runtime signal handling, panic-on-fault behavior, and crash register dumps on supported targets.
