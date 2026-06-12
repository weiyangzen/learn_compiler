# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_dynamic_shadow.cpp

## Purpose
This file reserves or discovers HWASan dynamic shadow memory. It also handles Android pre-mapped shadow through an ifunc resolver and supports aliasing-mode shadow/alias reservation outside Android and Fuchsia.

## Important APIs/Data Structures
Public functions are `FindDynamicShadowStart` and `InitShadowGOT`. Android-specific symbols include `__hwasan_shadow` and `__hwasan_premap_shadow`. Constants include Android `kMaxGranularity` and premap sizing based on `kShadowScale`.

## Control Flow
On Android, an ifunc resolver maps shadow early, `InitShadowGOT` patches the GOT entry before other resolvers use it, and `FindDynamicShadowStart` trims excess premap space or maps dynamically. On Fuchsia, shadow GOT setup is a no-op. On other platforms, `FindDynamicShadowStart` maps normal dynamic shadow or shadow plus aliases in `HWASAN_ALIASING_MODE`.

## Dependencies
The file depends on ELF/link headers, HWASan mapping constants, thread-list ring buffer sizing for alias mapping, sanitizer common mapping helpers, and sanitizer POSIX support.

## Integration Points
`hwasan.cpp` and platform initialization call this file during shadow setup. Android ifunc handling is an early-startup integration point before libc relocation is fully available.

## Risks
The Android path must avoid libc and external symbol access before relocation. Shadow sizing/alignment errors break the core memory mapping. Alias-mode mapping must reserve enough aliases without colliding with thread ring-buffer space.

## Test/Build Signals
Successful runtime initialization and shadow reservation are primary signals. Android static/dynamic startup tests, alias-mode x86_64 builds, and Fuchsia builds exercise the conditional paths.
