# Research: sources/linux/arch/m68k/include/asm/pgtable_no.h

## Purpose
Defines page table layout and helpers.

## Important APIs/Data Structures
- Constants/macros: `_M68KNOMMU_PGTABLE_H`, `pgd_present`, `pgd_none`, `pgd_bad`, `pgd_clear`, `pmd_offset`, `PAGE_NONE`, `PAGE_SHARED`, `PAGE_COPY`, `PAGE_READONLY`

## Control Flow
The header first pulls in `asm-generic/pgtable-nopud.h`, `linux/slab.h`, `asm/processor.h`, `asm/page.h`, `asm/io.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm-generic/pgtable-nopud.h`, `linux/slab.h`, `asm/processor.h`, `asm/page.h`, `asm/io.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/processor.h`, `sources/linux/arch/m68k/include/asm/page.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `processor.h`, `page.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
