# Research: sources/linux/arch/mips/mm/tlb-funcs.S

## Purpose
Defines assembly storage regions for runtime-generated MIPS TLB fastpath handlers. The actual instructions are synthesized later by `tlbex.c`.

## Important APIs/data structures
- `tlbmiss_handler_setup_pgd` reserves space for the PGD-setup helper and exports both start and end symbols.
- `handle_tlbm`, `handle_tlbs`, and `handle_tlbl` reserve `FASTPATH_SIZE * 4` bytes each for modify, store, and load fastpaths.
- End symbols such as `handle_tlbl_end` define bounds used by code generation and icache flushes.

## Control flow
There is no runtime algorithm here beyond placeholder layout. `tlbmiss_handler_setup_pgd` contains a dummy self-branch that `tlbex.c` later overwrites, and the other handler entry points are empty `.space` regions waiting for generated instructions.

## Dependencies
Depends on assembler macros from `asm/asm.h` and register naming from `asm/regdef.h`. Exported symbols are consumed by C-side handler builders.

## Integration points
`tlbex.c` writes synthesized handlers into these ranges, and other TLB code calls or flushes them via the exported boundary symbols.

## Risks
The reserved sizes are part of an implicit contract with the generator. If the generated fastpaths grow beyond the allocated space, `tlbex.c` panics.

## Test/build signals
`EXPORT_SYMBOL_GPL(tlbmiss_handler_setup_pgd)` and exported end labels show intended cross-file linkage. Correctness is validated indirectly when `build_tlb_refill_handler()` emits code without hitting overflow checks.
