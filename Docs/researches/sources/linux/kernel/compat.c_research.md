# Research: sources/linux/kernel/compat.c

## Purpose
This file provides generic compatibility helpers for 32-bit user ABI support on wider kernels. It implements selected compat syscalls and conversion helpers for signal masks, CPU affinity masks, rusage, sigevent, and bitmaps.

## Important APIs and Data Structures
Important exported or externally used functions include `put_compat_rusage()`, `get_compat_sigevent()`, `compat_get_bitmap()`, `compat_put_bitmap()`, and `get_compat_sigset()`. Compat syscall entry points include `compat_sys_sigprocmask` when requested by the architecture, plus `compat_sys_sched_setaffinity` and `compat_sys_sched_getaffinity`. Data structures include `compat_rusage`, `compat_sigevent`, `compat_sigset_t`, and compat integer/bitmap word types.

## Control Flow
The optional compat `sigprocmask` syscall copies the old blocked mask, reads a compat old signal set if provided, applies block/unblock/set semantics while filtering SIGKILL and SIGSTOP, then writes the old mask back if requested. Compat affinity set allocates a cpumask, imports a compat bitmap, and calls `sched_setaffinity()`. Compat affinity get validates length and alignment, calls `sched_getaffinity()`, and exports the cpumask as a compat bitmap.

Conversion helpers copy kernel structures to or from compat user layouts. `put_compat_rusage()` maps fields into a zeroed compat rusage before `copy_to_user()`. `get_compat_sigevent()` reads only fields needed by kernel timer/signal logic. `compat_get_bitmap()` and `compat_put_bitmap()` pack or unpack 32-bit compat words into native unsigned long bitmaps with unsafe user access regions. `get_compat_sigset()` handles endian-specific packing.

## Dependencies
The file depends on compat type definitions, user access helpers, signal and scheduler APIs, cpumask allocation, syscall wrappers, POSIX timer structures, rusage definitions, and architecture configuration symbols such as `__ARCH_WANT_SYS_SIGPROCMASK` and endian selection.

## Integration Points
Compat syscall tables route 32-bit userspace calls to these wrappers. Scheduler affinity syscalls use the native `sched_setaffinity()` and `sched_getaffinity()` after bitmap conversion. Signal and timer code use the exported conversion helpers to bridge compat user data into native kernel structures.

## Risks
User pointer access must validate lengths, alignment, and fault handling correctly. Bitmap conversion must preserve bit order across compat and native word sizes, especially on 64-bit kernels. Signal-mask conversion differs for big-endian systems. Affinity length checks must reject undersized buffers without truncating required CPUs.

## Test and Build Signals
Build coverage requires a compat-enabled architecture and, for `sigprocmask`, `__ARCH_WANT_SYS_SIGPROCMASK`. Runtime tests should run 32-bit user programs for signal mask operations, scheduler affinity set/get with varying buffer sizes, rusage retrieval, POSIX sigevent setup, bitmap conversion edge cases, and big-endian compat builds when available.
