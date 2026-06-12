# Research: sources/gcc/libsanitizer/tsan/tsan_platform_windows.cpp

## Purpose
This file is a minimal Windows platform stub for TSan. It satisfies the platform API surface expected by the shared runtime but does not currently implement substantive Windows-specific behavior.

## Important APIs/data structures
- `WriteMemoryProfile(char *buf, uptr buf_size, u64 uptime_ns)` exists but is empty.
- `InitializePlatformEarly()` exists but does nothing.
- `InitializePlatform()` exists but does nothing.

## Control flow
On Windows builds, the runtime can link against these symbols and call them during initialization and profiling, but all three functions immediately return. The real work must therefore happen elsewhere or remain unsupported on this target configuration.

## Dependencies
The file depends only on `sanitizer_platform.h`, `tsan_platform.h`, and the C runtime `<stdlib.h>`. There is no use of Windows APIs in this translation unit.

## Integration points
`tsan_rtl.cpp` and common platform declarations in `tsan_platform.h` expect these functions to exist. This file provides the no-op implementation that keeps cross-platform build plumbing intact.

## Risks
The risk is not hidden complexity but missing functionality. If other runtime code assumes Windows platform initialization, memory profiling, or validation has happened, behavior can diverge from POSIX/Apple paths. The stub form strongly suggests Windows support here is incomplete or delegated elsewhere.

## Test/build signals
Compilation is guarded by `SANITIZER_WINDOWS`. The absence of logic is itself the strongest build signal: this file is present to satisfy interfaces, not to validate runtime support. Any meaningful Windows enablement would require additional implementation and likely companion tests outside this file.
