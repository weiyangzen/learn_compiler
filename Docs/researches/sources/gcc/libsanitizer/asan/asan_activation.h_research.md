# Research: sources/gcc/libsanitizer/asan/asan_activation.h

## Purpose
This header exposes the minimal public interface for ASan runtime activation control. It exists to let other runtime units trigger deactivation and later restoration without depending on the implementation details in `asan_activation.cpp`.

## Important APIs/Data Structures
The file declares two functions in `__asan`: `AsanDeactivate()` and `AsanActivate()`. There are no structs, flags, or templates defined here.

## Control Flow
There is no runtime control flow in the header itself. Its role is to provide declarations so callers can invoke the activation state machine implemented elsewhere.

## Dependencies
The header is intentionally light and only depends on normal include guards and the `__asan` namespace. That keeps it usable from flag initialization and runtime startup code without pulling in allocator or flag internals.

## Integration Points
`asan_flags.cpp` includes this header so flag initialization logic can coexist with activation support. The implementation file `asan_activation.cpp` provides the actual behavior, and any startup/runtime code that wants to toggle the sanitizer depends on this declaration boundary.

## Risks
Because the header does not encode state or contracts, misuse is only caught at runtime by checks in `asan_activation.cpp`. Any signature drift between declaration and implementation would break linkage immediately.

## Test/Build Signals
The header is indirectly exercised by any build that compiles `asan_activation.cpp` and any runtime path that calls activation functions. There are no standalone tests or macros here beyond the include guard.
