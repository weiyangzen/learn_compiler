# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/memcpy_stubs.S

## Purpose
Provides tiny symbol stubs for `memcpy` and `backwards_memcpy` when linking the memmove validation target.

## Important APIs/Data Structures
Defines `FUNC_START(memcpy)` and `FUNC_START(backwards_memcpy)` entries that branch to the selected test implementations.

## Control Flow
No complex runtime flow; calls are redirected to the selftest symbols expected by the linked assembly.

## Dependencies
Depends on `asm/ppc_asm.h` for function start macros.

## Integration Points
Used only by the `memmove_64` target to satisfy symbol references without libc implementations interfering.

## Risks
Incorrect branch targets would make memmove validation test the wrong routine or recurse unexpectedly.

## Test/Build Signals
Build/link success of `memmove_64` is the main signal, followed by validator pass output.
