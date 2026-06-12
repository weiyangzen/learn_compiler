# Research: sources/linux/arch/powerpc/kernel/vdso64_wrapper.S

## Purpose
This file is the 64-bit counterpart to `vdso32_wrapper.S`, embedding the linked 64-bit vDSO shared object into the kernel image and exposing its boundaries.

## Important APIs/Data Structures
- Global symbols `vdso64_start` and `vdso64_end`.
- `.incbin "arch/powerpc/kernel/vdso/vdso64.so.dbg"` inserts the built binary.
- Stored in `.data..ro_after_init` with page alignment.

## Control Flow
No runtime control flow; it is a link-time container for the prebuilt vDSO image.

## Dependencies
- Depends on successful prior construction of `vdso64.so.dbg`.
- Used by `vdso.c` when building page lists and mapping the 64-bit vDSO.

## Integration Points
- Connects the vDSO build output to the main kernel image.
- Enables per-process mapping of the 64-bit vDSO text image.

## Risks
- The path and alignment are ABI-relevant; if the blob is malformed or not page-aligned, later mapping logic fails or misbehaves.

## Test/Build Signals
- Build/link-time only.
- Runtime validation is successful 64-bit vDSO mapping and use.
