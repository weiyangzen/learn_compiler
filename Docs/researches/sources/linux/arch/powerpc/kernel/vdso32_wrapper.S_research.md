# Research: sources/linux/arch/powerpc/kernel/vdso32_wrapper.S

## Purpose
This file embeds the fully linked 32-bit vDSO shared object into the kernel image as a page-aligned binary blob and exposes start/end symbols for it.

## Important APIs/Data Structures
- Global symbols `vdso32_start` and `vdso32_end`.
- `.incbin "arch/powerpc/kernel/vdso/vdso32.so.dbg"` includes the built image verbatim.
- The blob lives in `.data..ro_after_init`.

## Control Flow
There is no runtime logic. At link time the wrapper creates a page-aligned range containing the vDSO binary.

## Dependencies
- Requires `vdso32.so.dbg` to have been built already by the vDSO Makefile.
- Consumed by `vdso.c` through the external start/end symbols.

## Integration Points
- Bridges build artifacts into the main kernel link.
- `vdso.c` later maps pages from this embedded image into user processes.

## Risks
- Any mismatch in build ordering or path names breaks embedding.
- Page alignment matters because `vdso.c` constructs page lists from this blob.

## Test/Build Signals
- Link-time only.
- Correctness is indicated by successful kernel link and working 32-bit vDSO mappings at runtime.
