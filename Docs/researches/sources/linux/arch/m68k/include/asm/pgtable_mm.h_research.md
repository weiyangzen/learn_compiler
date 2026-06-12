# Research: sources/linux/arch/m68k/include/asm/pgtable_mm.h

## Purpose
Declares page table layout and helpers.

## Important APIs/Data Structures
- Types: `struct vm_area_struct`
- Call surface: `kernel_set_cachemode`, `pgprot_dmacoherent`, `m68k_vmalloc_end`
- Constants/macros: `_M68K_PGTABLE_H`, `set_pte`, `PMD_SHIFT`, `PMD_SIZE`, `PMD_MASK`, `PGDIR_SHIFT`, `PGDIR_SIZE`, `PGDIR_MASK`, `PTRS_PER_PTE`, `__PAGETABLE_PMD_FOLDED`

## Control Flow
The header first pulls in `asm-generic/pgtable-nopmd.h`, `asm-generic/pgtable-nopud.h`, `asm/setup.h`, `asm/processor.h`, `linux/sched.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `kernel_set_cachemode`, `pgprot_dmacoherent`.

## Dependencies
- Direct includes: `asm-generic/pgtable-nopmd.h`, `asm-generic/pgtable-nopud.h`, `asm/setup.h`, `asm/processor.h`, `linux/sched.h`, `linux/threads.h`, `asm/virtconvert.h`, `asm/sun3_pgtable.h`, `asm/mcf_pgtable.h`, `asm/motorola_pgtable.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`, `sources/linux/arch/m68k/include/asm/processor.h`, `sources/linux/arch/m68k/include/asm/virtconvert.h`, `sources/linux/arch/m68k/include/asm/sun3_pgtable.h`, `sources/linux/arch/m68k/include/asm/mcf_pgtable.h`, `sources/linux/arch/m68k/include/asm/motorola_pgtable.h`
- External linkage points referenced or exported here include `m68k_vmalloc_end`, `kernel_set_cachemode`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `setup.h`, `setup.h`, `processor.h`, `virtconvert.h`, `sun3_pgtable.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
