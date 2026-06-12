# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_preinit.cpp

## Purpose
Hooks RTSan initialization into the ELF preinit array when the platform supports it.

## Important APIs/Data Structures
Defines a static `preinit` function pointer in section `.preinit_array`, marked `used`, initialized to `__rtsan_init` under `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Control Flow
There is no explicit runtime function body. The loader invokes the preinit array entry before normal constructors, causing RTSan initialization to run early.

## Dependencies
Depends on `rtsan.h` for `__rtsan_init` and sanitizer internal definitions for `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Integration Points
Non-Apple RTSan CMake builds include this file in `RTRtsan_preinit` and link it into the static runtime. Non-instrumented unit tests also include it in their source list to validate runtime linkage shape.

## Risks
Preinit is platform-specific and unavailable on some targets. Direct preinit plus lazy initialization must not double-call `__rtsan_init`; `rtsan.cpp` guards lazy initialization with state checks.

## Test/Build Signals
Successful non-Apple RTSan runtime builds and startup of instrumented test binaries are the primary signals. Early interceptor availability in tests indicates the preinit path is working.

