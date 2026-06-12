# Research: sources/linux/arch/x86/hyperv/mmu.c

## Purpose
This file replaces remote TLB flush operations with Hyper-V hypercalls when the hypervisor advertises support, reducing the need for architectural IPIs.

## Important APIs/Data Structures
- `hyperv_flush_tlb_multi()` is the main replacement for `pv_ops.mmu.flush_tlb_multi`.
- `hyperv_flush_tlb_others_ex()` handles large VP-set cases using the extended Hyper-V flush hypercalls.
- `fill_gva_list()` encodes page ranges into the compact Hyper-V GVA-list format.

## Control Flow
- The fast path checks for a usable hypercall page and per-CPU input buffer, then fills a Hyper-V flush request using either an all-processors flag, a 64-bit processor mask, or an extended VP set.
- If the range is too large to encode in a single request, it falls back to flushing the whole virtual address space instead of a list.
- CPUs in lazy-TLB mode may be skipped unless freed page tables require a strict flush.
- Any unsupported condition or failed hypercall falls back to `native_flush_tlb_multi()`.

## Dependencies
- Depends on Hyper-V VP-number translation and per-CPU hypercall buffers.
- Uses core x86 TLB structures such as `flush_tlb_info`, CR3 masking, and PV MMU ops.

## Integration Points
- `hyperv_setup_mmu_ops()` installs the Hyper-V flush hook into `pv_ops.mmu` when Hyper-V recommends remote TLB flush hypercalls.
- Tracepoints in `asm/trace/hyperv.h` observe flush behavior.

## Risks
- CPU mask to VP-set translation failures silently trigger native fallback, which preserves correctness but can hide performance regressions.
- The distinction between lazy CPUs, full-address-space flushes, and list-based flushes is subtle and correctness-sensitive.

## Test/Build Signals
- Boot logs indicate whether Hyper-V remote TLB flush support was enabled.
- SMP memory-management stress, CPU hotplug, and page-table teardown workloads are good runtime validation.
