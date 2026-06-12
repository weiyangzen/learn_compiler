# Research: sources/linux/arch/arc/include/asm/mmu-arcv2.h

## Purpose
Declares the ARC architecture interface built around `is_pae40_enabled`, `mmu_setup_asid`, `ARC_REG_MMU_BCR`, and `ARC_REG_TLBPD0`.

## Important APIs/Data Structures
- Inline or declared helpers such as `is_pae40_enabled`, `mmu_setup_asid`, and `mmu_setup_pgd`: entry points consumed by ARC low-level code.
- Macros/constants such as `ARC_REG_MMU_BCR`, `ARC_REG_TLBPD0`, `ARC_REG_TLBPD1`, `ARC_REG_TLBPD1HI`, `ARC_REG_TLBINDEX`, and `ARC_REG_TLBCOMMAND`: compile-time contract exported by this header.
- Included headers `soc/arc/arc_aux.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_MMU_V3`, `CONFIG_ARC_MMU_V4`, `CONFIG_ARC_HAS_PAE40`, and `CONFIG_ISA_ARCV2` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `soc/arc/arc_aux.h`.
- Configuration coupling: `CONFIG_ARC_MMU_V3`, `CONFIG_ARC_MMU_V4`, `CONFIG_ARC_HAS_PAE40`, and `CONFIG_ISA_ARCV2`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `is_pae40_enabled`, `mmu_setup_asid`, `mmu_setup_pgd`, `ARC_REG_MMU_BCR`, `ARC_REG_TLBPD0`, and `ARC_REG_TLBPD1`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_MMU_V3`, `CONFIG_ARC_MMU_V4`, `CONFIG_ARC_HAS_PAE40`, and `CONFIG_ISA_ARCV2`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
