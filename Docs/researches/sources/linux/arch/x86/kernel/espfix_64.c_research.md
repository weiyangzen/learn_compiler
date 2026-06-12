# Research: sources/linux/arch/x86/kernel/espfix_64.c

## Purpose
This file implements the 64-bit `espfix` mitigation for IRET-to-16-bit-segment behavior. It builds per-CPU alias-mapped mini-stacks so returning to 16-bit user segments does not leak or truncate the upper stack-pointer bits.

## Important APIs/data structures
- Per-CPU `espfix_stack` and `espfix_waddr`: virtual alias and writable backing addresses.
- `espfix_pud_page` and `espfix_pages[]`: top-level page-table storage and backing pages for espfix stacks.
- `espfix_base_addr()`: computes the aliased mini-stack address for a CPU.
- `init_espfix_bsp()` and `init_espfix_ap()`: boot CPU and AP initialization paths.

## Control flow
- `init_espfix_bsp()` exits entirely on FRED systems, installs the espfix PUD into the kernel page tables, randomizes page/slot placement, and reuses the AP initialization path for CPU 0.
- `init_espfix_ap()` computes the target alias for the CPU, lazily allocates shared backing pages and intermediate page tables under a mutex, clones PUD/PMD/PTE mappings across the alias space, and records the virtual and writable addresses for the CPU.
- Each mini-stack page is mapped read-only in the alias space so faults during IRET fixup escalate cleanly to #DF handling.

## Dependencies
- x86 page-table allocation helpers, per-CPU storage, randomization helpers, CPU-to-node NUMA placement, paravirt page-table hooks, and espfix constants from `asm/espfix.h`.

## Integration points
- Consumed by the x86-64 entry/IRET path in assembly when returning to 16-bit LDT segments.
- Interacts with the double-fault path because espfix-induced faults are expected to recover through IST stacks.

## Risks
- This is subtle MMU/entry code: wrong alias geometry or protections would either fail to mitigate the leak or break 16-bit returns.
- It is intentionally bypassed on FRED systems, so entry code and this file must stay synchronized on feature semantics.

## Test/build signals
- Relevant only on x86-64 without FRED and with legacy 16-bit return paths.
- Validation is mostly regression-oriented: no stack leakage/corruption on 16-bit IRET scenarios and stable page-table setup across CPU hotplug/bring-up.
