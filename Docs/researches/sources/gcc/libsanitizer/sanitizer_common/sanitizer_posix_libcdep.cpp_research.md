# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix_libcdep.cpp

## Purpose
This file implements the libc-dependent half of the POSIX sanitizer runtime. It handles resource limits, core-dump policy, alternate signal stacks, fatal signal installation, stack-overflow classification, memory accessibility probes, fixed-address shadow mappings, stack-size adjustment for new threads, and simple subprocess lifecycle helpers.

## Important APIs/Data Structures
- Process and resource helpers:
  - `GetUid()`, `GetThreadSelf()`
  - `DisableCoreDumperIfNecessary()`
  - `StackSizeIsUnlimited()`, `SetStackSizeLimitInBytes()`
  - `AddressSpaceIsUnlimited()`, `SetAddressSpaceUnlimited()`
  - `Abort()`, `Atexit()`, `CreateDir()`, `SupportsColoredOutput()`
- Memory and mapping helpers:
  - `ReleaseMemoryPagesToOS()`
  - `SetShadowRegionHugePageMode()`
  - `DontDumpShadowMemory()`
  - `IsAccessibleMemoryRange()`, `TryMemCpy()`
  - `MmapFixedNoReserve()`, `MmapFixedSuperNoReserve()`
  - `MmapFixedNoAccess()`, `MmapNoAccess()`
  - `ReservedAddressRange::{Init,Map,MapOrDie,Unmap}`
- Signal machinery:
  - `SetAlternateSignalStack()`, `UnsetAlternateSignalStack()`
  - `InstallDeadlySignalHandlers()`
  - `IsSignalHandlerFromSanitizer()`, `SetSignalHandlerFromSanitizer()`
  - `SignalContext::IsStackOverflow()`
- Thread and subprocess helpers:
  - `internal_pthread_attr_getstack()`, `AdjustStackSize()`
  - `StartSubprocess()`, `IsProcessRunning()`, `WaitForProcess()`, `IsStateDetached()`
- The file also maintains `signal_handler_is_from_sanitizer`, a small atomic marker table used to cloak or identify installed handlers.

## Control Flow
1. Resource-limit helpers wrap `getrlimit` and `setrlimit`, with sanitizer-specific policy for core dumps and address-space limits.
2. Signal setup optionally allocates an alternate signal stack, then installs `sigaction` handlers for fatal signals based on `common_flags()` and current signal handling mode.
3. `SignalContext::IsStackOverflow()` classifies stack overflows heuristically from `siginfo_t`, stack pointer proximity, and `si_code`, with extra PowerPC decoding logic for stack-update instructions.
4. `IsAccessibleMemoryRange()` and `TryMemCpy()` use nonblocking pipes as a fault-tolerant probe mechanism: bad user pointers trigger `EFAULT` from kernel-mediated `read`/`write` rather than crashing the sanitizer.
5. Shadow mapping helpers reserve or remap fixed virtual-address ranges, optionally enabling huge pages and maintaining global mmap accounting.
6. `AdjustStackSize()` inspects pthread attributes and grows undersized stacks to accommodate sanitizer TLS and runtime overhead.
7. Subprocess helpers `fork`, redirect standard fds if requested, close inherited descriptors, `execve`, and provide wait/status utilities.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_flags.h`, `sanitizer_platform_limits_*`, `sanitizer_posix.h`, and `sanitizer_procmaps.h`.
- Uses libc and POSIX facilities directly: `pthread`, `sigaltstack`, `sigaction`, `getrlimit`, `madvise`, `mkdir`, `pipe`, `fcntl`, `fork`, `execve`, `waitpid`.
- Behavior is controlled heavily by `common_flags()` and signal handling policy from the broader sanitizer runtime.

## Integration Points
- Complements [sanitizer_posix.cpp](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.cpp): that file provides low-level mapping/file wrappers, while this one adds libc- and policy-dependent behavior.
- `InstallDeadlySignalHandlers()` is central to crash reporting and recovery paths used by multiple sanitizer frontends.
- `ReservedAddressRange` and fixed mapping helpers integrate directly with shadow memory reservation logic.
- The subprocess helpers support out-of-process symbolization or helper-tool workflows elsewhere in the sanitizer stack.

## Risks
- Signal handling code is subtle and highly platform dependent; incorrect flags or alternate-stack handling can fail only under crash conditions.
- The stack-overflow heuristic is architecture aware but still heuristic, so unusual fault patterns may be misclassified.
- Pipe-based accessibility probing avoids crashes but may be expensive for large ranges and depends on kernel `EFAULT` behavior.
- `AdjustStackSize()` can only warn when a user supplied an explicit but too-small stack; it cannot repair every caller configuration.

## Test/Build Signals
- Fatal-signal tests, shadow-memory initialization tests, and subprocess execution paths are the most direct runtime signals.
- The presence of architecture-specific stack-overflow logic and alternate-stack setup implies strong need for cross-architecture crash tests.
- Mapping and pipe-probing functions are likely exercised indirectly by many sanitizer regression tests, especially startup and report-generation paths.
