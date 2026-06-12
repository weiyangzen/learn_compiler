# Research: sources/linux/arch/arm/kernel/smp_tlb.c

## Purpose
This file implements ARM SMP TLB and branch-predictor maintenance, including broadcast helpers and the Cortex-A15/Brahma erratum 798181 workaround.

## Important APIs/data structures
- Public flush APIs: `flush_tlb_all()`, `flush_tlb_mm()`, `flush_tlb_page()`, `flush_tlb_kernel_page()`, `flush_tlb_range()`, `flush_tlb_kernel_range()`, `flush_bp_all()`.
- IPI callbacks: `ipi_flush_tlb_*()` and `ipi_flush_bp_all()`.
- Erratum support: `erratum_a15_798181_init()`, `erratum_a15_798181_handler`, `broadcast_tlb_a15_erratum()`.
- `struct tlb_args`: argument bundle for page/range flush IPIs.

## Control flow
Each public flush API decides whether local-only maintenance is enough or whether it must broadcast via `on_each_cpu*()` based on `tlb_ops_need_broadcast()`. Range/page operations package arguments in `struct tlb_args` and restore uaccess state around user-space flush helpers where required.

When `CONFIG_ARM_ERRATA_798181` is enabled, CPU/revision probing in `erratum_a15_798181_init()` selects partial or full workaround handlers. After certain TLB operations, the code optionally broadcasts extra barriers to relevant CPUs or affected mm users to avoid erratum-triggered stale translations.

## Dependencies
- Generic SMP cross-call helpers.
- ARM TLB and MM context helpers from `<asm/tlbflush.h>` and `<asm/mmu_context.h>`.
- Uaccess enable/restore helpers for user-range flush primitives.

## Integration points
- Serves as the architecture implementation behind generic mm/TLB invalidation paths on SMP ARM.
- Closely coupled with CPU identification and erratum handling initialized from `setup.c`.

## Risks
- TLB maintenance bugs lead to silent memory corruption or stale mappings.
- The erratum logic is revision-sensitive and must not over- or under-apply broadcasts.
- User-range flushes require correct uaccess state handling on remote CPUs.

## Test/build signals
- Config-sensitive to `CONFIG_ARM_ERRATA_798181` and SMP/TLB broadcast platform policy.
- Runtime validation is mostly stress under process migration, unmapping, and hotplug; failures tend to surface as rare memory faults or coherency issues rather than explicit logs.
