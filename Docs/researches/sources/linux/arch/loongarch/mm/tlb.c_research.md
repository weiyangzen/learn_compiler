# Research: sources/linux/arch/loongarch/mm/tlb.c

## Purpose
This file implements LoongArch TLB management: local invalidation primitives, per-mm and per-range shootdown behavior, software TLB update routines, page-table walker CSR setup, and exception-vector installation for TLB handlers.

## Important APIs/data structures
- Flush APIs: `local_flush_tlb_all()`, `local_flush_tlb_user()`, `local_flush_tlb_kernel()`, `local_flush_tlb_mm()`, `local_flush_tlb_range()`, `local_flush_tlb_kernel_range()`, `local_flush_tlb_page()`, `local_flush_tlb_one()`.
- Update APIs: `__update_tlb()` and huge-page helper `__update_hugetlb()`.
- Initialization: `tlb_init(int cpu)`, `setup_tlb_handler(int cpu)`, `setup_ptwalker()`.
- NUMA helper storage: `pcpu_handlers[NR_CPUS]`.

## Control flow
- Simple flush helpers dispatch to `invtlb_all()` with different scopes.
- `local_flush_tlb_mm()` invalidates an address space by dropping its ASID if valid; otherwise it clears the CPU from the mm cpumask.
- Range and page flush paths choose between targeted invalidation and ASID drop based on range size and ASID validity.
- `__update_tlb()` is skipped when hardware page-table walking is available. Otherwise it ensures the current task owns the target `mm`, handles huge mappings specially, aligns even/odd PTE pairs, probes the TLB, writes entrylo registers, and writes or updates the TLB slot.
- `setup_ptwalker()` programs `PWCTL0`, `PWCTL1`, `PGDH`, `PGDL`, and `TMID` CSRs according to configured page-table levels and hardware PTW support.
- `setup_tlb_handler()` flushes the local TLB, optionally swaps exception handlers to PTW variants, copies the refill handler into the refill vector on CPU 0, and on some NUMA/SMP builds allocates per-CPU exception-vector copies.
- `tlb_init()` sets default page-size CSRs and then installs handlers and emits debug page-bit definitions.

## Dependencies
- LoongArch CSR accessors and TLB instructions.
- MMU-context helpers such as `asid_valid()`, `drop_mmu_context()`, `cpu_asid()`.
- Exception tables and vector addresses like `tlbrentry`, `eentry`, `exception_table`.
- Huge-page conversion helper `pmd_to_entrylo()`.

## Integration points
- Generic Linux TLB flush hooks depend on these local primitives.
- Page-fault completion may call `__update_tlb()` to materialize mappings on software-managed TLB systems.
- Assembly handlers in `mm/tlbex.S` are installed from here.

## Risks
- Targeted range invalidation uses paired-page granularity (`PAGE_SIZE << 1`); wrong alignment would miss entries.
- Behavior diverges significantly between software-managed TLB and hardware PTW CPUs.
- Per-CPU exception-vector allocation under NUMA/SMP must keep instruction caches coherent and vector CSRs synchronized.

## Test/build signals
- Runtime signals: successful ASID rollover behavior, correct user/kernel shootdowns, and fault-free TLB refill/update.
- Debug signal: `output_pgtable_bits_defines()` emits page-bit constants under debug logging.
