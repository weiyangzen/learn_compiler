# Research: sources/llvm-project/compiler-rt/lib/asan/asan_preinit.cpp

## Purpose
Installs `__asan_init` into `.preinit_array` so ASan initializes at a very early process startup stage when the platform supports preinit arrays.

## Important APIs/Data Structures
The only runtime object is a `used` static function pointer named `preinit` placed in the `.preinit_array` section and initialized to `__asan_init`.

## Control Flow
The dynamic loader invokes `.preinit_array` entries before ordinary constructors in the main executable. This causes `__asan_init` to activate and initialize the runtime before instrumented global constructors run.

## Dependencies
Depends on `asan_internal.h` for `__asan_init` and the `SANITIZER_CAN_USE_PREINIT_ARRAY` platform gate.

## Integration Points
Complements `asan_rtl.cpp` initialization and dynamic preload initialization. It is specifically linked into the main executable for `-fsanitize=address`.

## Risks
Preinit support is platform-dependent. If this object is omitted or stripped, ASan may initialize later, exposing early constructors to uninitialized runtime state.

## Test/Build Signals
Build tests should verify the object contributes a `.preinit_array` entry only when `SANITIZER_CAN_USE_PREINIT_ARRAY` is true. Runtime tests should confirm ASan catches errors in global constructors.
