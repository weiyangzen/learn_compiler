# Research: sources/gcc/libsanitizer/hwasan/hwasan_platform_interceptors.h

## Purpose
This header disables most sanitizer_common interceptors for HWASan so the runtime can selectively opt back into only the wrappers it explicitly supports.

## Important APIs/Data Structures
Its surface is a long list of `#undef SANITIZER_INTERCEPT_*` followed by `#define SANITIZER_INTERCEPT_* 0`, with a few commented-out entries left available for re-enabling. There are no runtime data structures.

## Control Flow
All control flow is preprocessor-driven. By redefining the platform-interceptor feature macros before including sanitizer_common interceptor bodies, the header suppresses generation of many default wrappers. The comments explain that omission is deliberate and that uncommenting lines is the intended re-enable mechanism.

## Dependencies
It depends on `sanitizer_common/sanitizer_platform_interceptors.h`.

## Integration Points
`hwasan_interceptors.cpp` includes this file before importing sanitizer_common interceptor fragments. That inclusion pattern is what customizes the reused interceptor set for HWASan.

## Risks
The risk is maintenance drift: sanitizer_common can add new interceptors, and HWASan must decide whether to disable them here. Missing updates may silently enable wrappers HWASan did not audit.

## Test/Build Signals
Successful compilation of `hwasan_interceptors.cpp` against sanitizer_common is the main signal. The commented-out memintrinsic entries also signal which common interceptors HWASan intentionally keeps available.
