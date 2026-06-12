# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_linux.cpp

## Purpose
This file is the main Unix-like platform backend for sanitizer runtimes on Linux and closely related targets enabled by the top-level platform guard. It provides low-level syscall-based wrappers, early-process bootstrap helpers, signal-mask handling, `/proc`-driven process and thread discovery, thread creation shims, signal-context decoding, address-space sizing, and randomness helpers. The design goal is to keep sanitizer startup and failure handling independent of libc interception and resilient very early in process lifetime.

## Important APIs/data structures
- `SetSigProcMask`, `BlockSignals`, `ScopedBlockSignals`: central signal-mask helpers used to block asynchronous signals while preserving required unblocked signals such as synchronous fault signals and Linux-specific internal signals.
- `internal_*` wrappers: `internal_mmap`, `internal_open`, `internal_read`, `internal_sigprocmask`, `internal_clone`, `internal_fork`, `internal_waitpid`, `internal_prctl`, and many others expose direct syscall-oriented operations to the rest of sanitizer_common.
- `linux_dirent`: local directory-entry layout used by `internal_getdents` and `ThreadLister`.
- `ThreadLister`: reads `/proc/<pid>/task` using only internal syscalls, producing thread IDs and optional status text without relying on libc directory APIs.
- `SignalContext`: platform-specific decoding hooks such as `GetWriteFlag`, `InitPcSpBp`, `DumpAllRegisters`, and `IsTrueFaultingAddress`.
- `ForEachMappedRegion(link_map *, cb)`: walks ELF program headers from a loader `link_map` and invokes a callback for each mapped PT_LOAD segment.
- Memory sizing helpers: `GetMaxVirtualAddress`, `GetMaxUserVirtualAddress`, `GetPageSize`, `FindAvailableMemoryRange` stub, `GetRandom`.

## Control flow
- Startup-facing helpers begin with signal policy. `BlockSignals` fills a mask, conditionally preserves Linux-specific signals that must remain unblocked, and installs the mask; `ScopedBlockSignals` restores the old mask on destruction.
- Syscall wrappers are selected through platform and architecture guards. Most wrappers are thin, but file-stat wrappers include compatibility translation paths (`stat64_to_stat`, `kernel_stat_to_stat`, `statx_to_stat`) for ABI mismatches.
- Argument and environment discovery follows a staged strategy:
  - use `__libc_stack_end` when available,
  - otherwise parse `/proc/self/cmdline` and `/proc/self/environ`,
  - expose results through `GetArgv()` and `GetEnviron()`.
- `ThreadLister::ListThreads` opens `/proc/<pid>/task`, loops over `getdents` batches, parses numeric entries, and marks the result `Incomplete` if buffer pressure, short reads, or liveness checks suggest the kernel returned a partial listing.
- Architecture-specific `internal_clone` implementations build a child stack frame manually, invoke the raw clone syscall, run `fn(arg)` in the child, then exit with the function result. This avoids libc clone wrappers that would corrupt sanitizer assumptions about TLS or thread descriptors.
- Signal decoding paths inspect `ucontext_t` and, for some architectures, the faulting instruction or ESR bits to determine whether the access was a read or write. Register dumping and PC/SP/BP extraction are likewise architecture-specific.
- Address-space helpers compute a practical max virtual/user address by architecture, optional 32-bit kernel-area deduction, and page-size discovery through auxv, sysctl, or sysconf.
- `GetRandom` attempts platform entropy syscalls first (`getentropy`, `getrandom`), memoizes `ENOSYS` for `getrandom`, and falls back to `/dev/urandom`.

## Dependencies
- Internal sanitizer headers: `sanitizer_common.h`, `sanitizer_flags.h`, `sanitizer_getauxval.h`, `sanitizer_libc.h`, `sanitizer_linux.h`, `sanitizer_mutex.h`, `sanitizer_placement_new.h`, `sanitizer_procmaps.h`.
- System facilities: raw syscalls, `/proc`, `ucontext_t`, ELF loader metadata (`link_map`, `ElfW`), `pthread`, `personality`, `sigaction` kernel ABI, futexes, and entropy devices/syscalls.
- Architecture-specific syscall include fragments such as `sanitizer_syscall_linux_x86_64.inc`.

## Integration points
- This is the implementation body behind declarations in `sanitizer_linux.h` and many generic hooks declared elsewhere in `sanitizer_common`.
- Mutex/semaphore code in `sanitizer_mutex.*` depends on `FutexWait`, `FutexWake`, and `internal_sched_yield` from this file.
- Stop-the-world, symbolization, crash reporting, leak scanning, and module enumeration rely on `internal_clone`, `internal_fork`, `ThreadLister`, `ForEachMappedRegion`, and `SignalContext`.
- Startup code calls `InitializePlatformEarly`, `CheckASLR`, `CheckMPROTECT`, and `CheckNoDeepBind`.
- Higher-level code uses `GetEnv`, `GetArgv`, `GetEnviron`, `ReadBinaryName`, and `ReadLongProcessName` during early initialization and diagnostics.

## Risks
- The file is heavily architecture- and kernel-ABI-sensitive. Wrong register layouts, signal-frame assumptions, or syscall numbers can break startup, crash handling, or child-thread creation.
- `/proc` parsing is intentionally defensive but still subject to races; `ThreadLister` can only label results `Incomplete`, not make them consistent.
- Several functions intentionally bypass libc and interceptors, which is necessary early but increases maintenance cost when kernels or libc ABIs evolve.
- The Linux `internal_sigaction_norestorer` path documents a known hazard around `sa_restorer`; misuse can cause signal-delivery crashes or bad unwinding.
- `FindAvailableMemoryRange` is intentionally unavailable here, so platforms needing dynamic-range search must supply their own implementation elsewhere.

## Test/build signals
- The file is guarded by many compile-time platform branches and will only build when the target-specific ABI fragments are valid.
- Extensive `CHECK`, `DCHECK`, `UNREACHABLE`, and `UNIMPLEMENTED` markers show that correctness depends on invariant preservation more than graceful recovery.
- Inline comments reference concrete behavioral tests and historical bugs, including setuid signal masking, partial `/proc` thread reads, and Android page-size quirks.
- There is no self-contained test harness in this file; the main signals are successful multi-architecture compilation and runtime behavior of sanitizer startup, crash handling, and stop-the-world code.
