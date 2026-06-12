# Research: sources/linux/arch/powerpc/kernel/vdso/vdso64.lds.S

## Purpose
This linker script performs the same role as the 32-bit script for the 64-bit PowerPC vDSO: defining image layout, exported symbols, program headers, and retained fixup sections.

## Important APIs/Data Structures
- Places text, `.sfpr`, fixup sections, dynamic metadata, unwind sections, relocations, GOT/TOC data, and end symbols.
- Defines the `PHDRS` set and exports the 64-bit vDSO ABI through the `VERSION` block.
- Binds `VDSO_sigtramp_rt64` to `__kernel_start_sigtramp_rt64`.

## Control Flow
Pure build-time layout logic: arrange sections, preserve fixup ranges, expose selected symbols globally, and drop non-vDSO data sections like `.opd`, `.glink`, and writable data.

## Dependencies
- Shared linker/vDSO macro headers.
- Must align with sections emitted by the 64-bit assembly/C objects and the boot-time fixup code in `vdso.c`.

## Integration Points
- Produces the final `vdso64.so.dbg` image.
- Exported symbols define the 64-bit user-visible vDSO ABI.

## Risks
- Symbol visibility and aliasing are ABI commitments.
- The TOC/GOT and relocation handling are 64-bit specific; accidental section changes can break calling conventions or dynamic relocation expectations.

## Test/Build Signals
- Successful link/check of `vdso64.so.dbg` is the primary build signal.
- Runtime signals are correct vDSO symbol resolution and functioning time/getcpu/getrandom/sigtramp paths.
