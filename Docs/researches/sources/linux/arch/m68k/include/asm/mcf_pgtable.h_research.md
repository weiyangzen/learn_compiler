# Research: sources/linux/arch/m68k/include/asm/mcf_pgtable.h

## Purpose
Defines page table layout and helpers.

## Important APIs/Data Structures
- Call surface: `pte_val`, `pgd_val`, `pmd_none2`, `pmd_bad2`, `pmd_clear`
- Constants/macros: `_MCF_PGTABLE_H`, `CF_PAGE_LOCKED`, `CF_PAGE_EXEC`, `CF_PAGE_WRITABLE`, `CF_PAGE_READABLE`, `CF_PAGE_SYSTEM`, `CF_PAGE_COPYBACK`, `CF_PAGE_NOCACHE`, `CF_CACHEMASK`, `CF_PAGE_MMUDR_MASK`

## Control Flow
The header first pulls in `asm/mcfmmu.h`, `asm/page.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `pte_val`, `pgd_val`, `pmd_none2`, `pmd_bad2`, `pmd_clear`.

## Dependencies
- Direct includes: `asm/mcfmmu.h`, `asm/page.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/mcfmmu.h`, `sources/linux/arch/m68k/include/asm/page.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `mcfmmu.h`, `page.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations. Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
