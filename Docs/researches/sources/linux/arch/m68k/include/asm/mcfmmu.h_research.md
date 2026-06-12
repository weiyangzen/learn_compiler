# Research: sources/linux/arch/m68k/include/asm/mcfmmu.h

## Purpose
Defines MMU context or translation definitions.

## Important APIs/Data Structures
- Call surface: `__volatile__`, `cf_bootmem_alloc`, `cf_mmu_context_init`, `cf_tlb_miss`
- Constants/macros: `MCFMMU_H`, `MMUBASE`, `MMUCR`, `MMUOR`, `MMUSR`, `MMUAR`, `MMUTR`, `MMUDR`, `MMUCR_EN`, `MMUCR_ASM`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `__volatile__`, `cf_bootmem_alloc`, `cf_mmu_context_init`, `cf_tlb_miss`.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations. Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
