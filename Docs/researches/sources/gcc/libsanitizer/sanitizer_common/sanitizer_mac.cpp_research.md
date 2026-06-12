# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mac.cpp

## Purpose
This file is the Darwin platform backend for sanitizer runtimes. It implements libc wrappers, process spawning, environment and process-name discovery, stack/TLS queries, module listing, OS-version detection, crash-log and syslog integration, shadow-memory placement, Mach VM inspection, register dumping, random-number access, and pthread introspection hooks used to observe regular and GCD worker threads.

## Important APIs/data structures
- Low-level wrappers: `internal_mmap`, `internal_munmap`, `internal_open`, `internal_read`, `internal_spawn`, `internal_execve`, `internal_waitpid`, `internal_sigprocmask`, `internal_fork`.
- Darwin VM/shadow helpers: `RestrictMemoryToMaxAddress` is declared in the companion header; this file provides `MapDynamicShadow`, `FindAvailableMemoryRange`, `MemoryRangeIsAvailable`, `GetMaxUserVirtualAddress`, `GetMaxVirtualAddress`.
- Thread/stack/TLS helpers: `GetThreadStackTopAndBottom`, `TlsBaseAddr`, `TlsSize`, `GetThreadStackAndTls`, `GetTid`, `internal_start_thread`, `internal_join_thread`.
- Version helpers: `GetMacosAlignedVersion`, `GetDarwinKernelVersion`, `ParseVersion`, `MapToMacos`, `GetOSVersion`.
- Logging/crash reporting: `WriteOneLineToSyslog`, `LogMessageOnPrintf`, `LogFullErrorReport`, `CRAppendCrashLogMessage`, CrashReporter annotations buffer and mutexes.
- Signal support: `SignalContext::{GetWriteFlag, IsTrueFaultingAddress, InitPcSpBp, DumpAllRegisters}`.
- Module/process helpers: `ListOfModules::init`, `DumpProcessMap`, `FormatUUID`, `ReadBinaryName`, `GetArgv`, `GetEnviron`, `GetEnv`.
- Thread observation: `ThreadEventCallbacks`, `sanitizer_pthread_introspection_hook`, `InstallPthreadIntrospectionHook`.

## Control flow
- Memory mapping prefers direct syscall symbols `__mmap` and `__munmap` when available to avoid libmalloc hooks; large anonymous mappings may set a sanitizer VM tag and optionally use Darwin's `kXnuFastMmapFd`.
- `internal_spawn` first reserves low-numbered fds so `posix_openpt` cannot accidentally reuse stdin/stdout/stderr, then delegates to `internal_spawn_impl`, which creates a PTY pair, configures `posix_spawn` file actions, enables `POSIX_SPAWN_CLOEXEC_DEFAULT`, and returns the parent PTY fd.
- Environment and process-name discovery uses `_NSGetEnviron`, `_NSGetArgv`, and `_NSGetExecutablePath` plus `realpath`, avoiding slower symbolization-oriented fallbacks when possible.
- Early platform initialization:
  - detects whether fast mmap is supported from kernel version,
  - disables EXC_GUARD mmap exceptions on newer kernels when possible,
  - warms monotonic timebase state,
  - verifies that interceptors are actually active,
  - strips the sanitizer dylib from `DYLD_INSERT_LIBRARIES` so children do not inherit it unnecessarily.
- Version detection queries `kern.osproductversion` when available, otherwise approximates from `kern.osrelease`, then maps iOS/tvOS/watchOS versions into a macOS-aligned numbering scheme and caches the result atomically.
- Shadow-memory placement walks Mach VM regions with `mach_vm_region_recurse`, searches for suitably aligned gaps, and if needed relies on `RestrictMemoryToMaxAddress` to shrink the usable address space so the shadow fits.
- Crash reporting routes fatal output into either modern CrashReporter annotations or the older `__crashreporter_info__` mechanism and optionally mirrors reports to syslog / `os_log`.
- Pthread introspection hooks translate Darwin thread lifecycle events into sanitizer callbacks and specifically detect GCD workers by checking whether the CREATE event fires on `pthread_self()`.

## Dependencies
- Internal sanitizer subsystems: interception, file and libc helpers, flags, procmaps, ptrauth support, common flags and module structures.
- Darwin APIs: Mach VM/task APIs, `mach_absolute_time`, `sysctl`, `pthread_introspection`, PTY and spawn APIs, `malloc_zone_*`, CrashReporter, ASL / `os_log`, dyld shared cache queries.
- Weak runtime hooks such as `__tsan_set_in_internal_write_call` and optional direct syscall symbols `__mmap`, `__munmap`, `__fork`.

## Integration points
- Common sanitizer runtime code calls this file for nearly every OS-facing operation on Apple targets.
- The mac-specific malloc replacement code in `sanitizer_malloc_mac.inc` depends on `sanitizer_zone`, `MprotectMallocZones`, page size helpers, and many internal wrappers implemented here.
- Shadow-memory initialization, crash reporting, symbolization, leak scanning, and thread registration all consume facilities from this file.
- The pthread introspection hook is a key integration point for TSan-style thread tracking on GCD-managed worker threads.

## Risks
- Mach VM inspection and shadow placement are sensitive to sandbox restrictions; the file explicitly warns on `KERN_DENIED`.
- Interceptor verification assumes `puts` should resolve to the sanitizer wrapper; loading order mistakes cause a hard failure.
- TLS sizing on Darwin is heuristic (`TlsSize` is effectively fixed-size knowledge for x86 targets) and may become stale if the platform ABI changes.
- Several operations are intentionally unimplemented or stubbed (`internal_mremap`, alias mapping, memory profiling, some lock behavior), so callers must not assume Linux-level parity.
- The code mixes very-early-init work, loader state, and logging APIs that can create deadlock or reentrancy issues if called under the wrong locks.

## Test/build signals
- Build-time platform gating is extensive: this file only exists for `SANITIZER_APPLE`, with additional device/simulator and architecture branches.
- Runtime checks are assert-heavy and will fail fast if interceptors, sysctls, or Mach queries behave unexpectedly.
- Comments reference concrete historical Darwin issues such as main-thread stack-size bugs, EXC_GUARD failures, and launchd sysctl ordering.
- Practical validation comes from successful sanitizer startup, crash reporting, thread registration, and shadow mapping on supported macOS/iOS-family targets.
