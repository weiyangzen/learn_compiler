# Research: sources/linux/arch/m68k/include/asm/motorola_pgtable.h

## Purpose
Defines page table layout and helpers.

## Important APIs/Data Structures
- Call surface: `pte_val`, `pud_val`, `pte_write`, `pte_dirty`, `pte_young`, `pte_wrprotect`, `pte_mkclean`, `pte_mkold`, `pte_mkwrite_novma`, `pte_mkdirty`
- Constants/macros: `_MOTOROLA_PGTABLE_H`, `_PAGE_PRESENT`, `_PAGE_SHORT`, `_PAGE_RONLY`, `_PAGE_READWRITE`, `_PAGE_ACCESSED`, `_PAGE_DIRTY`, `_PAGE_SUPER`, `_PAGE_GLOBAL040`, `_PAGE_NOCACHE030`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `pte_val`, `pud_val`, `pte_write`, `pte_dirty`, `pte_young`.

## Dependencies
- External linkage points referenced or exported here include `m68k_pgtable_cachemode`, `m68k_supervisor_cachemode`, `mm_cachebits`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
