# Research: sources/linux/arch/x86/entry/vdso/vdso64/vgetcpu.c

## Purpose
Provides the 64-bit/x32 vDSO `getcpu()` object by including the shared x86 implementation from `common/vgetcpu.c`.

## Important APIs/Data Structures
The file only includes `common/vgetcpu.c`, inheriting `__vdso_getcpu` and `getcpu`.

## Control Flow
All control flow is inside the included common implementation.

## Dependencies
Depends on the shared common source and the 64-bit vDSO build configuration.

## Integration Points
This wrapper is the 64-bit-side twin of `vdso32/vgetcpu.c`, enabling object reuse while keeping directory-local build lists straightforward.

## Risks
Only wrapper/include mistakes are local to this file; semantic risks belong to the shared implementation and mapped vvar data.

## Test/Build Signals
Build signals are successful inclusion into the 64-bit image and optional x32 conversion. Runtime signals are fast `getcpu()` for native and x32 processes.
