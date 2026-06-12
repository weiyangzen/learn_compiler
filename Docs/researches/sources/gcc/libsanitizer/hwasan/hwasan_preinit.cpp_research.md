# Research: sources/gcc/libsanitizer/hwasan/hwasan_preinit.cpp

## Purpose
This file forces extremely early process initialization for HWASan-enabled executables by placing `__hwasan_init` into the ELF `.preinit_array` when the platform supports it.

## Important APIs/Data Structures
Its only substantive symbol is the static `preinit` variable placed in `section(".preinit_array")`, whose value is `__hwasan_init`.

## Control Flow
There is no ordinary function body. If `SANITIZER_CAN_USE_PREINIT_ARRAY` is true, the linker places the `preinit` pointer into the executable’s preinit array so startup calls `__hwasan_init` before normal constructors and before much of libc is active.

## Dependencies
It depends on `hwasan_interface_internal.h` and `sanitizer_internal_defs.h`.

## Integration Points
`Makefile.am` and `Makefile.in` treat the resulting object specially, copying it to `libhwasan_preinit.o` for installation. That object is part of the compiler/runtime integration story for very-early startup.

## Risks
Preinit ordering is powerful but brittle. Anything placed here must be safe before normal runtime initialization, and build/integration mistakes around the special object can silently remove early-init protection.

## Test/Build Signals
The `.preinit_array` section attribute is the primary signal. The dedicated install handling for `libhwasan_preinit.o` in the makefiles is the complementary build signal.
