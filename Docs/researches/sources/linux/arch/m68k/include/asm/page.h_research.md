# Research: sources/linux/arch/m68k/include/asm/page.h

## Purpose
Defines the core m68k page-table scalar wrapper types, exposes RAM extent globals, and dispatches to MMU or NOMMU page helpers according to configuration.

## Important APIs/Data Structures
- Types: `pmd_t`, `pte_t`, `pgd_t`, `pgprot_t`, `pgtable_t`
- Call surface: `_rambase`, `_ramstart`, `_ramend`
- Constants/macros: `_M68K_PAGE_H`, `PAGE_OFFSET`, `pmd_val`, `__pmd`, `pte_val`, `pgd_val`, `pgprot_val`, `__pte`, `__pgd`, `__pgprot`

## Control Flow
The header first pulls in `linux/const.h`, `asm/setup.h`, `asm/page_offset.h`, `vdso/page.h`, `asm/page_mm.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `linux/const.h`, `asm/setup.h`, `asm/page_offset.h`, `vdso/page.h`, `asm/page_mm.h`, `asm/page_no.h`, `asm-generic/getorder.h`, `asm-generic/memory_model.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`, `sources/linux/arch/m68k/include/asm/page_offset.h`, `sources/linux/arch/m68k/include/asm/page_mm.h`, `sources/linux/arch/m68k/include/asm/page_no.h`
- External linkage points referenced or exported here include `_rambase`, `_ramstart`, `_ramend`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `setup.h`, `setup.h`, `page_offset.h`, `page_mm.h`, `page_no.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
