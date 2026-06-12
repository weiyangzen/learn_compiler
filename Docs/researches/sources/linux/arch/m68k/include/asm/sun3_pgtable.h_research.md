# Research: sources/linux/arch/m68k/include/asm/sun3_pgtable.h

## Purpose
Defines page table layout and helpers.

## Important APIs/Data Structures
- Call surface: `pte_val`, `pte_none`, `pte_present`, `pmd_none2`, `pmd_bad2`, `pmd_present2`, `pmd_clear`, `pte_write`, `pte_dirty`, `pte_young`
- Constants/macros: `_SUN3_PGTABLE_H`, `VTOP`, `PTOV`, `_PAGE_NOCACHE030`, `_CACHEMASK040`, `_PAGE_NOCACHE_S`, `SUN3_PAGE_VALID`, `SUN3_PAGE_WRITEABLE`, `SUN3_PAGE_SYSTEM`, `SUN3_PAGE_NOCACHE`

## Control Flow
The header first pulls in `asm/sun3mmu.h`, `asm/virtconvert.h`, `linux/linkage.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `pte_val`, `pte_none`, `pte_present`, `pmd_none2`, `pmd_bad2`.

## Dependencies
- Direct includes: `asm/sun3mmu.h`, `asm/virtconvert.h`, `linux/linkage.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/sun3mmu.h`, `sources/linux/arch/m68k/include/asm/virtconvert.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `sun3mmu.h`, `virtconvert.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations. Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
