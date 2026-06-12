# Research: sources/gcc/libsanitizer/asan/asan_preinit.cpp

## Purpose
Ensures `__asan_init` runs at the earliest possible process-start phase on toolchains/platforms that support `.preinit_array`. This file is tiny but important for making sanitizer initialization precede instrumented global constructors and allocator use.

## Important APIs/data structures
- Static `.preinit_array` entry `preinit` pointing to `__asan_init`.
- Compile-time guard `SANITIZER_CAN_USE_PREINIT_ARRAY`.

## Control flow
There is no callable function body here. If the target supports preinit arrays, the linker places the `preinit` variable into `.preinit_array`, and the loader invokes `__asan_init` before regular constructors. If the guard is false, the file contributes nothing and initialization must occur through other platform mechanisms.

## Dependencies
- `asan_internal.h` for the declaration of `__asan_init`.
- Linker/loader support for `.preinit_array`.

## Integration points
- Part of the runtime bootstrap path that complements other initialization mechanisms such as interceptor-triggered lazy init.
- Particularly relevant for ensuring that early instrumented code sees initialized shadow mapping.

## Risks
- If a platform cannot use preinit arrays, early accesses may rely on slower lazy-initialization fallbacks instead.
- Loader/linker behavior around section ordering is critical; this file assumes the toolchain honors `.preinit_array` semantics.

## Test/build signals
- Successful startup of binaries with very early instrumented global initialization is the practical signal that this file’s path is functioning.
