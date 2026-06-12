# Research: sources/linux/arch/loongarch/lib/dump_tlb.c

## Purpose
This file provides debugging helpers that print LoongArch TLB register state and walk visible TLB entries for the current CPU.

## Important APIs/Data Structures
Public functions are `dump_tlb_regs()` and `dump_tlb_all()`, with `dump_tlb(int first, int last)` doing the actual iteration. It relies on CSR read/write helpers and TLB read instructions.

## Control Flow
`dump_tlb_regs()` prints the current register values directly. `dump_tlb()` saves the current probe state, iterates TLB indices, performs `tlb_read()`, filters invalid or ASID-mismatched entries, formats both halves of each entry including cacheability/dirty/valid/global/PLV and optional NX/NR bits, and finally restores the original CSR state.

## Dependencies
It depends on CPU/TLB CSR helpers, page-table bit definitions, current CPU data, and printk formatting support.

## Integration Points
These helpers are used for low-level debugging of MMU/TLB issues and are generally called from ad hoc debug code or crash investigation paths.

## Risks
The code is debug-oriented and manipulates live TLB probe state, so it must restore original CSR values correctly. Formatting assumptions also depend on 32-bit vs 64-bit entry layouts.

## Test/Build Signals
The signal is mostly operational: readable and accurate TLB dumps during debug sessions. Successful assembly/linking of the CSR/TLB helpers is the build prerequisite.
