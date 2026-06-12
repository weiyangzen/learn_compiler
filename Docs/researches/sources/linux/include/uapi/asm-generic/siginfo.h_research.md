# Research: sources/linux/include/uapi/asm-generic/siginfo.h

## Purpose
This UAPI header defines the generic Linux `siginfo_t`, `sigval_t`, and `sigevent_t` ABI layouts plus the signal-specific `si_code` constants used when signals carry extended information. It is consumed by userspace C libraries, signal-aware applications, ptrace/seccomp tooling, and kernel syscall wrappers that copy signal metadata across the user/kernel boundary.

## Important APIs and Data Structures
The central data type is `siginfo_t`, fixed at `SI_MAX_SIZE` bytes and backed by `union __sifields`. The union contains per-source payloads for `kill()`, POSIX timers, real-time queued signals, `SIGCHLD`, fault signals, `SIGPOLL`, and `SIGSYS`. Accessor macros such as `si_pid`, `si_uid`, `si_addr`, `si_pkey`, `si_perf_data`, `si_band`, `si_fd`, `si_syscall`, and `si_arch` expose the correct union members without requiring callers to know the internal field names.

`sigval_t` carries either an integer or user pointer for queued signals and timers. `sigevent_t` describes timer/message-queue notification requests, including `SIGEV_SIGNAL`, `SIGEV_NONE`, `SIGEV_THREAD`, and `SIGEV_THREAD_ID`.

The header also defines the `SI_*` origin codes and per-signal code ranges for `SIGILL`, `SIGFPE`, `SIGSEGV`, `SIGBUS`, `SIGTRAP`, `SIGCHLD`, `SIGPOLL`, `SIGSYS`, and `SIGEMT`.

## Control Flow
There is no runtime control flow. Compile-time conditionals select ABI layout details: `__ARCH_HAS_SWAPPED_SIGINFO` swaps `si_errno` and `si_code`, `__ARCH_SI_BAND_T` and `__ARCH_SI_CLOCK_T` allow architecture-specific field types, and `__ARCH_SIGEV_PREAMBLE_SIZE` allows architecture override of `sigevent_t` padding. `SI_FROMUSER()` and `SI_FROMKERNEL()` classify a received `siginfo_t` by the sign of `si_code`.

## Dependencies
The header includes `linux/compiler.h` for `__user`, `__force`, and related annotations, and `linux/types.h` for kernel UAPI integer, pid, uid, timer, and clock typedefs. It is normally included alongside generic or architecture signal headers that provide signal numbers and handler declarations.

## Integration Points
`siginfo_t` is passed through signal delivery, `rt_sigqueueinfo`, `waitid`, `signalfd`, ptrace signal injection/reporting, seccomp `SIGSYS`, POSIX timers, and libc signal APIs. Fault-related fields integrate with architecture exception handlers, memory tagging, protection keys, bounds checks, machine-check reporting, and perf `TRAP_PERF` delivery.

## Risks
The file is ABI-sensitive. Changing field order, size, or alignment can break existing binaries, especially because 32-bit `siginfo_t` is only 32-bit aligned and the header explicitly warns against adding fields that raise alignment. Architecture overrides must preserve the fixed 128-byte `siginfo_t` contract. The shared fault union also requires userspace to interpret fields only for the matching signal and `si_code`.

## Test and Build Signals
Build coverage comes from UAPI header compilation, libc header synchronization, and architecture signal builds. Runtime signals include signal-delivery tests, ptrace/seccomp tests, POSIX timer tests, `waitid()`/`SIGCHLD` tests, and ABI selftests that validate structure sizes and offsets across 32-bit, 64-bit, and compat configurations.
