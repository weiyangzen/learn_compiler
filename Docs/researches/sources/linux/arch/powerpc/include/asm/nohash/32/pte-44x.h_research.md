# Research: sources/linux/arch/powerpc/include/asm/nohash/32/pte-44x.h

## Purpose
Defines the Linux PTE and PMD bit layout for PPC44x cores, mapping software permission and cache bits onto the 44x TLB format while preserving support for swap PTEs and 36-bit ERPN storage.

## Important APIs/data structures
- `_PAGE_*` flags cover presence, read/write/exec, dirty/accessed, endianness, guarded, coherent, no-cache, and writethrough behavior.
- `_PMD_PRESENT`, `_PMD_PRESENT_MASK`, `_PMD_BAD`, and `_PMD_USER` describe the simplified PMD contract.
- `_PTE_NONE_MASK` preserves the high ERPN bits when testing for empty entries.
- `_PAGE_BASE_NC` and `_PAGE_BASE` provide default protection templates, with SMP-dependent coherence.

## Control flow
This header is declarative. Other pgtable code composes and tests PTE values with these masks, while swap logic depends on the rule that only the low bits distinguish present entries from encoded swap entries.

## Dependencies
Includes `asm/pgtable-masks.h`, which derives higher-level Linux protection presets from the low-level `_PAGE_*` definitions.

## Integration points
Included by the 32-bit nohash pgtable layer when `CONFIG_44x` is enabled. Its bit assignments feed mapping setup, permission transitions, and TLB refill logic.

## Risks
The file explicitly notes that 44x packing is constrained by hardware TLB words and swap encoding. Any change to low-bit allocation can corrupt swap interpretation or TLB programming.

## Test/build signals
Signals include successful `CONFIG_44x` builds and runtime checks of permission transitions, cache-inhibited mappings, and swap/non-swap PTE discrimination.
