# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_interface_internal.h

## Purpose
This header declares the private C ABI between compiler-emitted HWASan instrumentation, sanitizer common code, and the HWASan runtime implementation.

## Important APIs/Data Structures
The exported interface includes initialization (`__hwasan_init`, `__hwasan_init_static`), module hooks, load/store callbacks, match-all variants, noabort variants, tagging helpers, tag generation, shadow testing/printing, longjmp/vfork handlers, unaligned load/store helpers, allocator tagging toggles, thread enter/exit hooks, memory intrinsics, error callback registration, and fiber-switch stubs.

## Control Flow
The header has no executable flow, but its declarations define how instrumented code enters the runtime for memory accesses, pointer tagging, stack history, memory intrinsics, and process/thread lifecycle events.

## Dependencies
It includes sanitizer internal definitions, POSIX platform limits, and `<link.h>`. It aliases sanitizer integer types into the extern "C" block for ABI declarations.

## Integration Points
`hwasan.cpp`, memintrinsics, platform files, allocation wrappers, preinit code, and compiler-generated code all depend on these symbols. Dynamic loader and sanitizer hooks use the library loaded/unloaded declarations.

## Risks
This is an ABI-sensitive file. Renaming, removing, or changing signatures can break instrumented programs and compiler/runtime compatibility. The interface includes many architecture- and platform-dependent symbols whose implementations are conditional elsewhere.

## Test/Build Signals
Link success for instrumented programs is the strongest build signal. Runtime tests for each emitted callback family validate the declarations against definitions.
