# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_preinit.cpp

## Purpose
This file arranges very early HWASan initialization by placing `__hwasan_init` into `.preinit_array` when supported.

## Important APIs/Data Structures
The key object is a static `preinit` function pointer marked `section(".preinit_array")` and `used`, initialized to `__hwasan_init`.

## Control Flow
There is no normal function body. When the platform supports preinit arrays, the dynamic loader invokes `__hwasan_init` before regular constructors.

## Dependencies
It depends on `hwasan_interface_internal.h` for `__hwasan_init` and sanitizer internal definitions for `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Integration Points
`CMakeLists.txt` builds this as `RTHwasan_preinit` and links it into static runtimes and the `clang_rt.hwasan-preinit` runtime. It supports startup ordering for instrumented code.

## Risks
Preinit is platform-dependent. If not linked or not supported, initialization must occur through constructor paths, which may be later than some instrumented startup code expects.

## Test/Build Signals
Static executable startup tests and sanitizer initialization-order tests validate this file. Build artifacts should include the preinit object/runtime on supported platforms.
