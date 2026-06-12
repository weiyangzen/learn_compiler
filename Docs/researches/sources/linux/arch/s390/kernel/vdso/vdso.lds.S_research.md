# Research: sources/linux/arch/s390/kernel/vdso/vdso.lds.S

## Purpose
- Linker script for the s390 vDSO shared object, defining segment layout, exported symbols, note placement, alternative-instruction sections, and strict data-discard rules.

## Important APIs and Data Structures
- `SECTIONS` maps text, rodata, altinstructions, dynamic data, relocations, GOT, debug sections, and discards writable data/BSS.
- `PHDRS` forces a single read/execute PT_LOAD plus PT_DYNAMIC, PT_NOTE, and PT_GNU_EH_FRAME program headers.
- `VERSION` script exports only the supported `__kernel_*` entry points.

## Control Flow
- Not executable code, but link-time flow is: emit VVAR symbols, place headers, text, readonly payloads, metadata, then discard forbidden sections and constrain visibility through the version script.

## Dependencies
- s390 vDSO macros (`VDSO_VVAR_SYMS`, `VDSO_VERSION_STRING`), generic linker-script helpers, page-size constants, and the C/assembly objects listed in the vDSO Makefile.

## Integration Points
- `vdso.c` expects `.altinstructions` to exist so it can patch alternatives in the embedded ELF.
- User-space ABI depends on the exported symbol set and read-only single-load-segment layout.

## Risks
- Linker-script changes can silently alter ABI, permissions, or exported symbols and break glibc or kernel-side vDSO lookup.
- Writable sections are intentionally discarded; accidental data reliance in vDSO objects would be broken by design.

## Test/Build Signals
- Successful `vdso.so.dbg` linking and vDSO validation are the primary signals.
- Runtime signals include correct symbol export and functioning read-only mapping semantics.
