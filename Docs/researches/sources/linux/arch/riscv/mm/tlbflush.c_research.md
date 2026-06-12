# Research: sources/linux/arch/riscv/mm/tlbflush.c

## Purpose
This file implements RISC-V local and remote TLB invalidation for kernel mappings, user address spaces, huge mappings, and deferred unmap batching. It chooses among per-page invalidations, whole-ASID flushes, local IPIs, and SBI remote fence calls depending on CPU topology and hardware capabilities.

## Important APIs/Data Structures
`tlb_flush_all_threshold` controls when a range flush degrades to a full flush. `struct flush_tlb_range_data` packages ASID, start, size, and stride for IPI-based remote invalidation. Core entry points include `flush_tlb_all()`, `flush_tlb_mm()`, `flush_tlb_mm_range()`, `flush_tlb_page()`, `flush_tlb_range()`, `flush_tlb_kernel_range()`, `flush_pmd_tlb_range()`, `flush_pud_tlb_range()`, and the batch hooks `arch_tlbbatch_*()`.

## Control Flow
The local path funnels through `local_flush_tlb_range_asid()`, which decides between a single-page flush, an all-ASID flush, or a thresholded range loop. That loop uses `SINVAL.VMA` plus the required `SFENCE.W.INVAL` and `SFENCE.INVAL.IR` sequencing when the `SVINVAL` extension exists; otherwise it issues repeated page flushes. Global paths call `__flush_tlb_range()`, which derives the ASID from `mm->context.id`, checks whether only the current CPU is involved, and otherwise chooses SBI remote fences or synchronous `on_each_cpu_mask()` IPIs. `flush_tlb_range()` also adjusts its stride for hugetlb mappings and further decomposes stride when Svnapot requires invalidating each constituent entry. Batch unmap support accumulates cpumasks and finishes with a global-range flush on the union of touched CPUs.

## Dependencies
The file depends on architecture MMU-context code, CPU feature detection for `SVINVAL` and Svnapot, SBI remote fence support, CPU hotplug masks, hugetlb helpers, and MMU notifier callbacks. The ASID path depends on `cntx2asid()` and `mm_cpumask(mm)`.

## Integration Points
This is the architecture TLB backend used by generic page-fault handling, unmap paths, THP/hugetlb transitions, kernel page-attribute changes, and secondary MMU notifiers such as virtualization or device-side TLB consumers. The batch hooks integrate with the generic unmap batching framework.

## Risks
Incorrect stride or ASID selection can leave stale translations live. The hugetlb and Svnapot logic is especially sensitive because the hardware invalidation granularity is not always the apparent mapping size. Remote invalidation also depends on choosing the right transport: local flush, SBI, or CPU IPIs.

## Test/Build Signals
The file exposes many standard architecture flush entry points expected by the MM core and changes behavior based on `CONFIG_TRANSPARENT_HUGEPAGE` and runtime CPU features. Practical signals are successful page-table transitions, correct hugetlb behavior, and absence of stale-TLB bugs under SMP, SBI-backed systems, and Svnapot/Svinval-capable CPUs.
