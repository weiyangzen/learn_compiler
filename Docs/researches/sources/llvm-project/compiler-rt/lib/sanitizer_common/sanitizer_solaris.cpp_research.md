# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_solaris.cpp

## Purpose
Provides Solaris implementations of sanitizer internal syscall/libc wrapper functions and timing/synchronization stubs.

## Important APIs/Data Structures
- `_REAL` and related macros declare Solaris private libc entry points such as `_open`, `_read`, and large-file variants.
- Implements `internal_munmap`, `internal_mprotect`, `internal_open`, `internal_read`, `internal_write`, `internal_stat`, `internal_lseek`, `internal_sigprocmask`, `internal_fork`, and related wrappers.
- `NanoTime`, `internal_clock_gettime`, `FutexWait`, and `FutexWake` provide platform hooks.

## Control Flow
Most functions are thin pass-through wrappers to Solaris libc/private symbols or sanitizer-compatible replacements. `internal_filesize` calls `internal_fstat` and returns the file size. Sleep and yield wrappers use Solaris `nanosleep` and `sched_yield`. Futex wait/wake are no-op stubs.

## Dependencies
Depends on Solaris libc ABI, private underscore-prefixed symbols, `sanitizer_solaris.h`, sanitizer platform limits, and common internal type definitions.

## Integration Points
All Solaris sanitizer runtime code uses these wrappers to avoid direct libc calls in generic code. Procmaps, symbolizer subprocesses, file I/O, and process control rely on them.

## Risks
Private symbol availability and 32/64-bit file-offset selection are ABI-sensitive. No-op futex functions may limit synchronization behavior if generic code expects waking. Wrapper signatures must match sanitizer internal declarations exactly.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Solaris build/link success is critical, plus runtime tests covering file I/O, process execution, signal masks, sleeps, and map reading.
