# Research: sources/gcc/libsanitizer/hwasan/hwasan_dynamic_shadow.h

## Purpose
This small header declares the dynamic-shadow startup API shared between the core runtime and platform-specific shadow-mapping logic.

## Important APIs/Data Structures
It exports two functions in `namespace __hwasan`: `uptr FindDynamicShadowStart(uptr shadow_size_bytes)` and `void InitShadowGOT()`. There are no data structures beyond the `uptr`-based interface.

## Control Flow
The header itself contains no runtime logic. Its role is to let `hwasan.cpp` call platform-specific shadow initialization without knowing whether the implementation will use Android premapped shadow, Fuchsia no-op handling, or generic dynamic mapping.

## Dependencies
It depends only on `sanitizer_internal_defs.h` for `uptr`.

## Integration Points
`hwasan.cpp` includes this header and uses both declarations during startup. `hwasan_dynamic_shadow.cpp` is the concrete implementation provider.

## Risks
The main risk is API drift: the function names are simple, but they are startup-critical and must match the implementation exactly. Since this header lives in the early-init path, even minor signature changes would break initialization immediately.

## Test/Build Signals
The include guard and the two exported declarations are the only direct signals. Successful linkage between `hwasan.cpp` and `hwasan_dynamic_shadow.cpp` is the practical validation.
