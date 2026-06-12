# Research: sources/linux/arch/powerpc/mm/nohash/tlb.c

## Purpose
- Provides the C-side TLB invalidation routines for no-hash PowerPC MMUs, including per-mm, per-page, range, and kernel-range flushes.
- Defines software-visible supported page-size tables used by flush code and by other MMU setup paths.

## Important APIs/Data Structures
- `local_flush_tlb_mm()`, `local_flush_tlb_page()`, and `local_flush_tlb_page_psize()` implement local invalidations on non-8xx systems.
- `flush_tlb_mm()`, `flush_tlb_page()`, `flush_tlb_range()`, `flush_tlb_kernel_range()`, and `tlb_flush()` are the exported SMP-aware interfaces used by generic MM teardown and fault paths.
- `mmu_psize_defs[]` and `mmu_get_tsize()` translate Linux page-size identifiers into hardware TLB size encodings.

## Control Flow
- Local flushes snapshot `mm->context.id` with preemption disabled and call assembly helpers such as `_tlbil_pid()` or `_tlbil_va()` only when the context is valid.
- SMP global flushes either broadcast with `_tlbivax_bcast()` when the MMU advertises it or send IPIs that run `do_flush_tlb_mm_ipi()` / `do_flush_tlb_page_ipi()` on the relevant CPUs.
- Range flushes currently degrade to either a single-page flush or a full-mm flush; `early_init_mmu()` only tweaks broadcast capability on 47x cooperative partitions.

## Dependencies
- Relies on the assembly entry points exported by `tlb_low.S` and on page-size globals from the wider PowerPC MMU layer.
- Uses `mm_cpumask()`, `mm_is_core_local()`, `smp_call_function_many()`, hugetlb helpers, and flattened device tree access.

## Integration Points
- Generic MMU-gather code reaches `tlb_flush()` during page-table teardown, while page fault and page-attribute code call the page/mm-specific interfaces.
- Context management in `mmu_context.c` assumes these flushes clear reused ASIDs before a stale context is reassigned.

## Risks
- The range path is intentionally unoptimized; large invalidation-heavy workloads can pay full-mm flush cost even when only a subset of translations changed.
- Correctness depends on the PID snapshot semantics described in the comments: concurrent PID reassignment is tolerated only because the API promises to flush entries present before the call.
- Broadcast invalidation paths are feature-gated at runtime; misdetected hardware support would produce either unnecessary IPIs or incorrect flush scope.

## Test/Build Signals
- Compilation and generated behavior depend on `CONFIG_SMP`, `CONFIG_PPC_E500`, `CONFIG_PPC_8xx`, `CONFIG_PPC_47x`, and hugetlb configuration.
- The exports (`EXPORT_SYMBOL`) indicate these routines are part of the architecture ABI used by generic MM and other PowerPC subsystems.
- There are no unit tests here; useful signals are boot-time MMU setup success and stable TLB behavior across SMP invalidation workloads.
