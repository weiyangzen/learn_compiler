# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mac.cpp

## Purpose
`sanitizer_mac.cpp` is the Apple platform implementation for sanitizer_common. It provides Darwin syscall/libc wrappers, process and thread information, malloc-zone support hooks, OS version handling, crash/syslog reporting, signal-context decoding, dynamic shadow placement, memory-map inspection, randomness, and pthread introspection for GCD worker threads.

## Important APIs/Data Structures
- `internal_mmap`, `internal_munmap`, `internal_open`, `internal_read`, `internal_write`, `internal_spawn`, `internal_sigprocmask`, `internal_fork`, and related functions implement sanitizer libc wrappers on Darwin.
- `MprotectMallocZones` keeps `sanitizer_zone` as the default malloc zone when libmalloc protects `malloc_zones`.
- `GetThreadStackTopAndBottom`, `TlsBaseAddr`, `TlsSize`, and `GetThreadStackAndTls` expose stack/TLS ranges.
- `GetMacosAlignedVersion`, `GetDarwinKernelVersion`, `ParseVersion`, and related helpers normalize macOS/iOS/tvOS/watchOS versions.
- `LogMessageOnPrintf`, `LogFullErrorReport`, `WriteOneLineToSyslog`, and crash reporter globals integrate sanitizer reports with Apple crash logs and `os_log`.
- `FindAvailableMemoryRange`, `MapDynamicShadow`, `MemoryRangeIsAvailable`, and `GetAppReservedRanges` support shadow-memory placement.
- `InstallPthreadIntrospectionHook` registers callbacks for pthread lifecycle events, including GCD workers.

## Control Flow
The file is enabled under `SANITIZER_APPLE`. It first defines libc wrapper functions, choosing direct weak syscalls such as `__mmap`/`__munmap` when available and using Darwin-specific mmap tags for sanitizer mappings. Process utilities then expose environment, executable path, page size, thread IDs, stacks, TLS, and module lists. Initialization calls `InitializePlatformEarly`, enabling XNU fast mmap on supported x86_64 kernels, disabling mmap EXC_GUARD behavior on newer kernels, initializing monotonic timebase, verifying interceptors, and stripping sanitizer runtime entries from `DYLD_INSERT_LIBRARIES`.

Crash reporting appends output to CrashReporter state and writes summarized errors to `os_log` or ASL depending on OS version. Shadow placement walks Mach VM regions to find gaps, optionally restricts high memory, and validates availability against dyld shared cache. The pthread introspection hook forwards create/start/terminate/destroy events to sanitizer callbacks while preserving any previous hook.

## Dependencies
The file depends on Darwin Mach APIs, dyld APIs, pthread, malloc zones, sysctl, posix_spawn, os_log/ASL, CrashReporter client annotations, `ucontext_t`, pointer authentication helpers, and sanitizer_common allocation/string/vector/mutex abstractions.

## Integration Points
AddressSanitizer, ThreadSanitizer, UndefinedBehaviorSanitizer, RealtimeSanitizer, and shared sanitizer code rely on this file for Apple runtime startup, shadow-memory placement, symbol/module reporting, process logging, and thread lifecycle tracking. The malloc-zone globals connect to `sanitizer_malloc_mac.inc`. `RestrictMemoryToMaxAddress` is declared in `sanitizer_mac.h` and implemented in the libc-dependent companion.

## Risks
Darwin behavior varies significantly by OS family, simulator/device, kernel version, sandbox policy, and architecture. Mach VM queries can return `KERN_DENIED`, which affects memory-map search and diagnostics. Interceptor verification and environment stripping rely on dyld naming and early initialization order. Pthread introspection is a global hook and must chain previous hooks correctly. The file contains many architecture-specific register accesses and pointer-auth stripping requirements.

## Test/Build Signals
Strong signals include Apple platform compiler-rt builds for macOS, iOS simulator/device, tvOS/watchOS guards, and x86_64/arm64. Runtime tests should cover malloc-zone replacement, dyld environment stripping, interceptor verification failures, dynamic shadow mapping under reserved ranges, crash log/syslog output, signal register extraction, `MemoryRangeIsAvailable` with shared cache overlap, and GCD worker thread callback registration.
