# Research: sources/linux/arch/arm64/include/asm/tlbflush.h

## Purpose
This header implements the arm64 TLB invalidation machinery, including raw TLBI instruction wrappers, range invalidation, stage-1/stage-2 handling, notifier coupling, erratum workarounds, and batching semantics.

## Important APIs/data structures
Important elements include raw TLBI macros `__tlbi()` and `__TLBI_VADDR()`, TTL helpers like `get_trans_granule()`, erratum hooks `sme_dvmsync*()`, TLBI op wrappers `vae1is`, `vale1is`, `ipas2e1is`, the range encoder `__tlbi_range()`, core sync helpers `__tlbi_sync_s1ish*()`, public flush entry points `flush_tlb_all()`, `flush_tlb_mm()`, `flush_tlb_range()`, `flush_tlb_page()`, `flush_tlb_kernel_range()`, and lower-level interfaces `__flush_tlb_range()` and `__flush_tlb_page()`. It also defines `tlbf_t` and flag values `TLBF_NOWALKCACHE`, `TLBF_NOSYNC`, `TLBF_NONOTIFY`, and `TLBF_NOBROADCAST`, plus flush-decision helpers `__pte_flags_need_flush()` and `pte_needs_flush()`.

## Control flow
This file’s control flow is rich. It chooses translation-granule codes from `PAGE_SIZE`, optionally accumulates DVMSync targets for erratum 4193714, optionally adds TTL hints when CPUs support `ARM64_HAS_ARMv8_4_TTL`, and picks between single-entry TLBI and TLBI RANGE sequences based on hardware support, alignment, and page count. `__do_flush_tlb_range()` decides whether the request is too large and should fall back to `flush_tlb_mm()`, selects the exact TLBI opcode family based on `TLBF_NOWALKCACHE`/`TLBF_NOBROADCAST`, issues notifier callbacks unless suppressed, and synchronizes with either full broadcast DSB/TLBI sync or local-only barriers. Batched page unmaps rely on `TLBF_NOSYNC` during accumulation and a later `arch_tlbbatch_flush()` to complete synchronization.

## Dependencies
It depends on `linux/mm_types.h`, `linux/mmu_notifier.h`, `linux/sched.h`, and arm64-specific MMU/cputype headers. It also relies on `lpa2_is_enabled()` and KVM LPA2 helpers supplied elsewhere.

## Integration points
`asm/pgtable.h` and `asm/tlb.h` are tightly coupled to this file. Generic MM teardown, mprotect, THP collapse/split, KVM stage-2 invalidation, erratum workarounds, and mmu notifier users all rely on these flush paths.

## Risks
This is one of the most correctness-critical headers in the set. Wrong barriers or TLBI opcode selection cause stale translations, random faults, or use-after-free of page tables. TTL hints are dangerous if the wrong level is supplied. The local-only and no-sync flags intentionally weaken default safety and therefore demand careful caller discipline. There is also an explicit `BUG()` for an impossible flag combination, which shows the code assumes some states must never occur.

## Test/build signals
Validation comes from MM stress, unmap/mprotect races, huge-page transitions, KVM memory management, and notifier-heavy subsystems. Configuration coverage should include TLBI RANGE support, LPA2, and erratum 4193714. Internal signals include the explicit `BUG()` on an invalid flag combination and the page-range limit fallback that avoids overly large DVM sequences.
