# Research: sources/linux/arch/x86/mm/tlb.c

## Purpose
This is the main x86 TLB management implementation. It handles ASID/PCID selection, CR3 construction, context-switch TLB behavior, local and remote shootdowns, global-ASID/broadcast flushing, temporary MM switching, speculation-mitigation hooks, and debugfs tuning for flush granularity.

## Important APIs/data structures
- ASID/PCID helpers: `kern_pcid()`, `user_pcid()`, `build_cr3()`, `choose_new_asid()`, `invalidate_user_asid()`.
- Global-ASID logic: `use_global_asid()`, `mm_free_global_asid()`, `consider_global_asid()`, `broadcast_tlb_flush()`.
- Context-switch APIs: `switch_mm()`, `switch_mm_irqs_off()`, `leave_mm()`, `initialize_tlbstate_and_flush()`.
- Flush engines: `flush_tlb_mm_range()`, `flush_tlb_multi()`, `flush_tlb_all()`, `flush_tlb_kernel_range()`, `flush_tlb_one_kernel()`, `flush_tlb_one_user()`, `flush_tlb_local()`, `__flush_tlb_all()`, `arch_tlbbatch_flush()`.
- Temporary address-space helpers: `use_temporary_mm()` and `unuse_temporary_mm()`.
- Key state includes per-CPU `cpu_tlbstate`, `cpu_tlbstate_shared`, `last_mm_ctx_id`, and `struct flush_tlb_info`.

## Control flow
- On a context switch, `switch_mm_irqs_off()` compares the incoming `mm` against the current one, applies IBPB/L1D/PCE mitigation rules as needed, ensures `mm_cpumask` visibility, chooses or reuses an ASID, and reloads CR3 only when required.
- Range flushes increment `mm->context.tlb_gen`, package the request in `flush_tlb_info`, then choose between local flush, IPI-based remote flush, or hardware-assisted broadcast invalidation using global ASIDs.
- `flush_tlb_func()` runs on the target CPU, compares local vs requested vs global TLB generation numbers, and chooses a partial-user flush or a full local flush before updating local generation state.
- Kernel-range and kernel-global flushes bypass `mm` tracking and use `INVLPGB`, `INVPCID`, `INVLPG`, or IPI fallbacks depending on hardware support.
- Temporary-MM helpers switch to an alternate `mm` without scheduler awareness, intended for sensitive short-lived mappings.

## Dependencies
- Depends on `mmu_context`, PTI layout rules, CPU feature detection, CR3/INVPCID/INVLPGB primitives, cpumask/IPI infrastructure, and mitigation feature toggles.
- Uses `mm_cpumask(mm)` and `mm->context.tlb_gen` as the coherence contract with generic MM unmap paths.

## Integration points
- `pti.c` influences PCID space partitioning and dual user/kernel invalidation semantics.
- `pgtable.c` and generic MM flush paths depend on the range flush APIs implemented here.
- KVM and other low-level code use exported helpers like `__get_current_cr3_fast()` and `__flush_tlb_all()`.

## Risks
- The file encodes a large amount of hardware- and mitigation-specific policy; regressions can produce stale translations, excessive flushes, or security holes.
- Correctness depends on careful ordering between `mm_cpumask`, `loaded_mm`, CR3 writes, and `tlb_gen` increments.
- Temporary MM usage is intentionally constrained; sleeping or interruption in the wrong place can break assumptions.

## Test/build signals
- `tlb_single_page_flush_ceiling` is exposed through debugfs for tuning and observation.
- Tracepoints and VM TLB accounting events are updated throughout the file.
- Runtime warnings guard CR3 mismatches, ASID exhaustion anomalies, and unexpected state transitions; there are no standalone selftests here.
