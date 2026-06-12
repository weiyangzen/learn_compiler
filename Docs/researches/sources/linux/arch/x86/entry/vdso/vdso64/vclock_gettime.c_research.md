# Research: sources/linux/arch/x86/entry/vdso/vdso64/vclock_gettime.c

## Purpose
Provides the 64-bit/x32 vDSO time-wrapper object by including the shared x86 implementation from `common/vclock_gettime.c`.

## Important APIs/Data Structures
The file contains only `#include "common/vclock_gettime.c"`. The included source exports the 64-bit-oriented `__vdso_*` time symbols and weak aliases used by both native 64-bit and x32 images.

## Control Flow
All control flow lives in the included common source, which selects the 64-bit structure variants under the current build defines.

## Dependencies
Depends on the shared common source and on `BUILD_VDSO64` from the 64-bit Makefile.

## Integration Points
This wrapper keeps the 64-bit image object list simple while reusing the shared implementation body.

## Risks
The wrapper is trivial; risks are inherited from the common implementation and from ensuring the correct compile-time ABI define is active.

## Test/Build Signals
Build signals are successful inclusion into `vdso64.so.dbg` and optional x32 conversion. Runtime signals are correct fast 64-bit or x32 time interfaces in user space.
