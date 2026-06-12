# Research: sources/linux/arch/powerpc/kernel/reloc_64.S

## Purpose
`reloc_64.S` is the PPC64 self-relocator. It adjusts the kernel image to a desired final address by processing a constrained subset of ELF64 RELA relocations.

## Important APIs/Data Structures
- `_GLOBAL(relocate)`: entry point taking the desired final kernel address in `r3`.
- Dynamic tags handled: `RELA`, `RELASZ`, `RELAENT`.
- Relocation types handled: `R_PPC64_RELATIVE` and `R_PPC64_UADDR64`.
- Embedded pointers `p_dyn`, `p_rela`, `p_sym`, and `p_st` locate dynamic metadata and `_stext`.

## Control Flow
- The code captures a runtime PC, computes runtime addresses for relocation metadata, and scans the dynamic section for RELA location, total size, and entry size.
- It computes the current offset and final relocation delta from `_stext` and the desired final address.
- It iterates over each RELA record with CTR-based looping.
- `R_PPC64_RELATIVE` uses only `r_offset` and `r_addend`; `R_PPC64_UADDR64` also resolves a symbol value from `.dynsym`.
- Each stored relocated address is adjusted by the final delta and written back in place.

## Dependencies
- Depends on ELF64 RELA record layout, 24-byte `elf64_sym` entries, and PowerPC64 instruction set conventions.
- Uses the linker-provided dynamic metadata symbols.

## Integration Points
- Early boot uses this relocator whenever the PPC64 kernel image must move before normal execution.
- `prom_init.c` explicitly calls `relocate()` around secure-mode entry, so this file is part of the secure-guest boot path too.

## Risks
- The routine handles only two relocation types; any broadened linker output would require matching assembly support.
- Unlike the 32-bit relocator, this file does not perform explicit instruction-cache maintenance, so its correctness assumes the handled relocations only affect data that does not need immediate icache invalidation.

## Test/Build Signals
- Correct link-time production of `.dynamic`, `.rela.dyn`, and `.dynsym` is assumed.
- Runtime success is effectively “kernel continues booting at the relocated address,” especially through the secure-guest relocation round-trip.
