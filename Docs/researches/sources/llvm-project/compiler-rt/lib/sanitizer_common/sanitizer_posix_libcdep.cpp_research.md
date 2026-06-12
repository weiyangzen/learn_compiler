# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_posix_libcdep.cpp

## Purpose
Implements POSIX sanitizer helpers that depend on libc or pthread behavior. The file manages resource limits, signal stacks and handlers, memory advice, stack sizing, accessible-memory probing, reserved address ranges, subprocess creation, and process waiting.

## Important APIs/Data Structures
- Identity and memory advice: `GetUid`, `GetThreadSelf`, `ReleaseMemoryPagesToOS`, `SetShadowRegionHugePageMode`, and `DontDumpShadowMemory`.
- Resource limits and termination: `DisableCoreDumperIfNecessary`, `StackSizeIsUnlimited`, `SetStackSizeLimitInBytes`, `AddressSpaceIsUnlimited`, `SetAddressSpaceUnlimited`, `Abort`, `Atexit`, `CreateDir`, and `SupportsColoredOutput`.
- Signal support: `SetAlternateSignalStack`, `UnsetAlternateSignalStack`, `IsSignalHandlerFromSanitizer`, `SetSignalHandlerFromSanitizer`, `InstallDeadlySignalHandlers`, and `SignalContext::IsStackOverflow`.
- Memory probing/copying: `IsAccessibleMemoryRange` and `TryMemCpy`.
- Mapping helpers: `MmapFixedNoReserve`, `MmapFixedSuperNoReserve`, `ReservedAddressRange::Init`, `ReservedAddressRange::Map`, `ReservedAddressRange::MapOrDie`, `ReservedAddressRange::Unmap`, `MmapFixedNoAccess`, and `MmapNoAccess`.
- Thread/process helpers: `internal_pthread_attr_getstack`, `AdjustStackSize`, `StartSubprocess`, `IsProcessRunning`, `WaitForProcess`, and `IsStateDetached`.
- Static state: `signal_handler_is_from_sanitizer[64]` tracks which handlers were installed by sanitizer code.

## Control Flow
Resource-limit helpers wrap `getrlimit`/`setrlimit` and die on unexpected failures. Signal setup optionally allocates an alternate stack with `MmapOrDie`, installs `SA_SIGINFO | SA_NODEFER` handlers for deadly signals, optionally marks them as sanitizer-owned, and restores/unmaps alternate stacks on teardown. Accessible-memory checks and safe copy use nonblocking pipes so kernel `read`/`write` reports `EFAULT` instead of taking a process fault. Subprocess creation forks, remaps requested stdio fds, closes all other fds via `close_range` or a fallback loop, and `execve`s in the child.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_flags.h`, NetBSD/POSIX/Solaris platform-limit headers, `sanitizer_posix.h`, and `sanitizer_procmaps.h`.
- Uses libc/pthread/signal/resource headers: `errno`, `fcntl`, `pthread`, `signal`, `stdlib`, `sys/mman`, `sys/resource`, `sys/stat`, `sys/time`, `sys/wait`, and `unistd`.
- Depends on sanitizer internals including `common_flags()`, `GetHandleSignalMode`, `GetTlsSize`, `MemoryMappingLayout`, `MmapNamed`, `MmapOrDie`, `UnmapOrDie`, `internal_*` wrappers, `at_scope_exit`, and reporting functions.

## Integration Points
Allocator and shadow-memory setup call the memory-advice and fixed-mapping helpers. Crash reporting and signal interception use alternate-stack and deadly-signal installation. Thread creation paths use `AdjustStackSize` to ensure sanitizer TLS fits. Symbolization and external tools use subprocess helpers. Sandbox preparation caches memory mappings before filesystem access may be restricted.

## Risks
- Signal handler state is a fixed 64-entry atomic array; unusual platforms with larger signal numbers need guarding through `SetSignalHandlerFromSanitizer`.
- Pipe-based memory probing is clever but expensive and depends on `EFAULT` behavior for invalid user memory.
- `MmapFixed` uses `MAP_FIXED`, so incorrect callers can replace live mappings.
- `StartSubprocess` runs after `fork`; child-side code must remain async-signal-safe enough before `execve`.
- `AdjustStackSize` can only warn when callers provide an insufficient preallocated stack.

## Test/Build Signals
Important tests include alternate signal stack install/uninstall, deadly signal handler installation, stack-overflow classification, core-dump limit handling, resource-limit setters, accessible-memory probing for valid and invalid ranges, `TryMemCpy` partial/error behavior, fixed reserved address range mapping/unmapping, subprocess fd remapping, and wait/status helpers. Platform builds should exercise Linux, Apple, FreeBSD, NetBSD, Solaris, and Go-disabled branches where applicable.
