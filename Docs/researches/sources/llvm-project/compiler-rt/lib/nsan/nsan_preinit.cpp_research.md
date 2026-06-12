# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_preinit.cpp

## Purpose
This file arranges early NSan runtime initialization through the ELF preinit array when supported.

## Important APIs/Data Structures
It references `__nsan_init` and defines a static `nsan_preinit` function pointer placed in the `.preinit_array` section with `used` attribute under `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Control Flow
There is no normal function body. On supported platforms, the loader invokes the preinit-array entry before ordinary constructors, causing `__nsan_init` to run early.

## Dependencies
The file depends on `nsan.h` for `__nsan_init` and sanitizer internal definitions for `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Integration Points
`CMakeLists.txt` builds this source into the static runtime preinit object library on non-Apple platforms. It ensures the runtime is initialized before instrumented code or global constructors need shadow state.

## Risks
Preinit availability is platform-dependent. If omitted where early initialization is required, global constructors or early libc calls may run before NSan maps shadow memory or installs interceptors. If used incorrectly, it can conflict with dynamic runtime initialization sequencing.

## Test/Build Signals
Build signal is successful inclusion in `RTNsan_preinit`. Runtime signal is NSan being initialized before application constructors and before intercepted allocation paths are exercised.
