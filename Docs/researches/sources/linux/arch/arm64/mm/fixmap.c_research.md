# Research: sources/linux/arch/arm64/mm/fixmap.c

## Purpose
This file initializes and manipulates the ARM64 fixmap region, including early boot page tables for fixed virtual addresses and FDT remapping.

## Important APIs/Data Structures
The important APIs are `early_fixmap_init()`, `__set_fixmap()`, and `fixmap_remap_fdt()`. The main local data structures are the boot-time `bm_pte`, `bm_pmd`, and `bm_pud` arrays that back the fixmap space before the normal MM subsystem is fully available.

## Control Flow
Early init walks from P4D/PUD/PMD levels down, allocating static bootstrap tables for the fixmap range. `__set_fixmap()` translates a fixed-address index into a PTE update and flushes the TLB for that address. `fixmap_remap_fdt()` validates the device-tree physical address, maps an initial page to read the header, validates the size, and extends the mapping if the full blob spans more than one page.

## Dependencies
It depends on fixmap and early page-table helpers, TLB flush support, and libfdt accessors. It is built as part of the base MM objects in [`sources/linux/arch/arm64/mm/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/Makefile).

## Integration Points
This file bridges the earliest boot mapping needs with later fixed-address users. The FDT remap path is an early boot integration point with the device-tree parser.

## Risks
The main risks are wrong fixmap range sizing, incorrect bootstrap table indexing, and incomplete validation of FDT mapping boundaries. Early boot mapping bugs usually fail before normal diagnostics are fully available.

## Test/Build Signals
Signals are successful early boot on DT systems, correct fixmap updates without TLB issues, and clean FDT discovery when the blob spans one or more pages.
