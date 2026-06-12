# Research: sources/linux/arch/loongarch/include/asm/tlbflush.h

## Purpose
Declares the TLB flush API used by MM code when address-space updates must be made visible to LoongArch translation hardware.

## Important APIs/Data Structures
Key types: `mm_struct`, `vm_area_struct`. Notable macros/constants: `__ASM_TLBFLUSH_H`, `flush_tlb_all`, `flush_tlb_mm`, `flush_tlb_range`, `flush_tlb_kernel_range`, `flush_tlb_page`, `flush_tlb_one`. Key entry points: `local_flush_tlb_all`, `local_flush_tlb_user`, `local_flush_tlb_kernel`, `local_flush_tlb_mm`, `local_flush_tlb_range`, `local_flush_tlb_kernel_range`, `local_flush_tlb_page`, `local_flush_tlb_one`, `flush_tlb_all`, `flush_tlb_mm`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `local_flush_tlb_all`, `local_flush_tlb_user`, `local_flush_tlb_kernel`, `local_flush_tlb_mm`, `local_flush_tlb_range`, `local_flush_tlb_kernel_range`, `local_flush_tlb_page`, `local_flush_tlb_one`, `flush_tlb_all`, `flush_tlb_mm`. Behavior changes materially under configuration guards such as `CONFIG_SMP`.

## Dependencies
Direct dependencies visible in this file include `linux/mm.h`. Important configuration gates are `CONFIG_SMP`.

## Integration Points
It integrates tightly with generic MM and fault-handling code, which expects these arch hooks to obey Linux-wide semantics while encoding LoongArch-specific hardware details.

## Risks
MMU bitfield or invalidation mistakes here can create silent corruption, permission bypasses, or stale translations that are difficult to reproduce. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SMP`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
