# Research: sources/linux/arch/x86/entry/vdso/vdso64/vdsox32.lds.S

## Purpose
Defines the x32 vDSO linker/version script, reusing the shared 64-bit code layout but exporting the smaller x32-facing symbol set.

## Important APIs/Data Structures
The file sets `BUILD_VDSOX32`, includes `common/vdso-layout.lds.S`, and exports only `__vdso_*` symbols for time, gettimeofday, getcpu, and clock-getres under `LINUX_2.6`.

## Control Flow
Like the other vDSO linker scripts, it is purely a link-time policy file: inherit common layout, then constrain symbol visibility for the x32 image.

## Dependencies
Depends on the shared layout script and on the x32-converted objects created by `vdso64/Makefile`.

## Integration Points
This file is the x32 user ABI contract. It differs from `vdso64.lds.S` mainly by exposing only the internal `__vdso_*` names rather than the broader public alias set.

## Risks
Because x32 reuses 64-bit code with different object format and symbol policy, wrong exports are easy to miss. Any mismatch between this script and the converted objects can produce a valid-looking image with a broken ABI surface.

## Test/Build Signals
Build signals are successful linking of `vdsox32.so.dbg` and expected dynamic symbol output. Runtime signals are correct x32 process resolution of the exported `__vdso_*` functions.
