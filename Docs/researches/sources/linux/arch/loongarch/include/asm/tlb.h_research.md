# Research: sources/linux/arch/loongarch/include/asm/tlb.h

## Purpose
Defines LoongArch TLB shootdown, MMU gather, and invalidation helpers that connect generic page-table teardown to hardware TLB behavior.

## Important APIs/Data Structures
Key types: `invtlb_ops`, `mmu_gather`, `vm_area_struct`. Notable macros/constants: `__ASM_TLB_H`, `tlb_flush`. Key entry points: `__volatile__`, `BUILD_BUG_ON`, `tlb_flush`, `vm_flags_init`, `flush_tlb_mm`, `flush_tlb_range`, `handle_tlb_load`, `handle_tlb_store`, `handle_tlb_modify`, `handle_tlb_refill`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `__volatile__`, `BUILD_BUG_ON`, `tlb_flush`, `vm_flags_init`, `flush_tlb_mm`, `flush_tlb_range`, `handle_tlb_load`, `handle_tlb_store`, `handle_tlb_modify`, `handle_tlb_refill`.

## Dependencies
Direct dependencies visible in this file include `linux/mm_types.h`, `asm/cpu-features.h`, `asm/loongarch.h`, `asm-generic/tlb.h`.

## Integration Points
It integrates tightly with generic MM and fault-handling code, which expects these arch hooks to obey Linux-wide semantics while encoding LoongArch-specific hardware details.

## Risks
MMU bitfield or invalidation mistakes here can create silent corruption, permission bypasses, or stale translations that are difficult to reproduce.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
