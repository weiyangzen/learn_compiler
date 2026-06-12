# Research: sources/linux/arch/xtensa/include/asm/tlbflush.h

## Purpose
- Defines the Xtensa TLB flushing API and exposes the low-level inline probe, invalidate, and write primitives used by refill and flush code.

## Important APIs/Data Structures
- Public flush entry points `local_flush_tlb_*()` and SMP wrappers `flush_tlb_*()`.
- Inline hardware helpers such as `itlb_probe()`, `dtlb_probe()`, `invalidate_*tlb_entry()`, `set_*tlbcfg_register()`, `set_ptevaddr_register()`, `write_*tlb_entry()`, and test-only readback helpers.

## Control Flow
- UP builds alias global flush names directly onto the local implementations; SMP builds expect out-of-line broadcast-capable functions.
- The inline helpers pair ISA operations with `isync` or `dsync` as required, with special `_no_isync` variants reserved for bulk invalidation patterns.

## Dependencies
- Depends on processor macros, MM types such as `pte_t`, and the Xtensa MMU instruction set.

## Integration Points
- Used by TLB refill handlers in `entry.S`, generic MM TLB invalidation paths, and optional debug tooling.

## Risks
- The sync discipline around `iitlb`, `idtlb`, `witlb`, and `wdtlb` is easy to get wrong and can yield stale mappings only under specific pipelines or SMP races.
- The file also exposes non-ISA debug reads, which should remain clearly segregated from normal logic.

## Test/Build Signals
- Build signal is successful compilation of TLB-management code in both UP and SMP modes.
- Runtime signals are correct shootdowns, refill behavior, and no stale-user-mapping bugs under page faults or unmaps.
