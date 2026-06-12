# Research: sources/linux/arch/mips/mm/tlb-r3k.c

## Purpose
Implements TLB maintenance for R2000/R3000-style MIPS MMUs. It handles full, range, page, and kernel-range invalidation plus TLB updates and wired entries.

## Important APIs/data structures
- Flush helpers: `local_flush_tlb_from()`, `local_flush_tlb_all()`, `local_flush_tlb_range()`, `local_flush_tlb_kernel_range()`, `local_flush_tlb_page()`.
- Update paths: `__update_tlb()` and `add_wired_entry()`.
- `tlb_init()` clears the TLB and calls `build_tlb_refill_handler()`.
- Uses `cpu_context()`, `cpu_asid_mask()`, CP0 entry/index registers, and `current_cpu_data.tlbsize`.

## Control flow
Most operations save interrupts, switch `EntryHi` to the target ASID or address, probe for matching entries, clear `EntryLo`, and rewrite indexed or random TLB entries as needed. Large range flushes fall back to `drop_mmu_context()` or full flush rather than iterating. `tlb_init()` clears from entry zero and synthesizes the refill handler.

## Dependencies
Depends on MMU-context helpers, low-level TLB primitives, boot/setup state, and the runtime code generator in `tlbex.c`.

## Integration points
These functions are the architecture hooks used by generic MM code on R3k-class systems. `tlb_init()` is the bridge to the generated refill handler fastpath.

## Risks
The file relies on CP0 hazard comments and sequencing rather than richer abstraction. A bad ASID, wrong page alignment, or incorrect wired-entry policy would produce silent address-space corruption.

## Test/build signals
The `DEBUG_TLB` traces and the call to `build_tlb_refill_handler()` are the main observable hooks. Validation generally comes from booting an R3k-style target and exercising context switches and page faults.
