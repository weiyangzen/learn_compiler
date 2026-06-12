# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_malloc_mac.cpp

## Purpose
Adapts the sanitizer_common malloc-zone replacement layer to standalone LSan on macOS. It maps common malloc-zone macro hooks to LSan allocator functions.

## Important APIs/Data Structures
Important definitions include `COMMON_MALLOC_ZONE_NAME`, `COMMON_MALLOC_ENTER`, `COMMON_MALLOC_SANITIZER_INITIALIZED`, `COMMON_MALLOC_MEMALIGN`, `COMMON_MALLOC_MALLOC`, `COMMON_MALLOC_REALLOC`, `COMMON_MALLOC_CALLOC`, `COMMON_MALLOC_POSIX_MEMALIGN`, `COMMON_MALLOC_VALLOC`, and `COMMON_MALLOC_FREE`. The file includes `sanitizer_malloc_mac.inc` to generate the actual zone implementation.

## Control Flow
The control flow is macro expansion: macOS malloc-zone callbacks enter through sanitizer_common generated code, ensure LSan initialization, collect stack traces where appropriate, and delegate to `lsan_*` allocation or free routines.

## Dependencies
Depends on `lsan_allocator.h`, `lsan_interceptors.cpp` initialization state through `lsan_inited`, and sanitizer_common's `sanitizer_malloc_mac.inc`.

## Integration Points
Integrates with macOS system malloc zones and the standalone LSan allocator. It complements C++ and libdispatch interceptors by making C allocation APIs pass through LSan on Darwin.

## Risks
Risks include macro contract drift with `sanitizer_malloc_mac.inc`, missing force-lock hooks, and differences between Darwin malloc-zone behavior and POSIX allocation interceptors.

## Test/Build Signals
Build signals are Darwin runtime builds that include the common malloc-zone template. Tests should cover malloc, calloc, realloc, memalign, posix_memalign, valloc, and free through the macOS malloc zone.

