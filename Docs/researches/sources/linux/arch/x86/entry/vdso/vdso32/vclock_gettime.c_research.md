# Research: sources/linux/arch/x86/entry/vdso/vdso32/vclock_gettime.c

## Purpose
Provides the 32-bit vDSO time-wrapper object by including the shared x86 implementation from `common/vclock_gettime.c`.

## Important APIs/Data Structures
The file contains only `#include "common/vclock_gettime.c"`. The included source exports the 32-bit ABI time, gettimeofday, and clock-get* symbols appropriate for this image.

## Control Flow
No standalone logic exists here; all control flow lives in the shared included source.

## Dependencies
Depends entirely on `vdso/common/vclock_gettime.c` and the build defines from `vdso32/Makefile` such as `BUILD_VDSO32`.

## Integration Points
This wrapper lets the 32-bit image reuse the common implementation while still producing a separate object in the `vdso32` build.

## Risks
The wrapper itself is trivial. Risks are inherited from the shared implementation and from using the correct compile-time defines so the included source chooses 32-bit-compatible structures and exports.

## Test/Build Signals
Build signals are successful preprocessing and linkage into `vdso32.so.dbg`. Runtime signals are the same as for the common implementation: correct 32-bit fast time syscalls from user space.
