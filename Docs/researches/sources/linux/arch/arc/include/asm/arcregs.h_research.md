# Research: sources/linux/arch/arc/include/asm/arcregs.h

## Purpose
Defines the ARC auxiliary-register map and the C structures used to decode build-configuration registers at runtime.

## Important APIs/Data Structures
- Data structures such as `struct bcr_identity`, `struct bcr_isa_arcv2`, `struct bcr_uarch_build`, and `struct bcr_mmu_3`: describe hardware state or architecture-owned metadata layouts.
- Inline or declared helpers such as `is_isa_arcv2` and `is_isa_arcompact`: entry points consumed by ARC low-level code.
- Macros/constants such as `ARC_REG_AUX_DCCM`, `ARC_REG_ERP_CTRL`, `ARC_REG_DCCM_BASE_BUILD`, `ARC_REG_CRC_BCR`, `ARC_REG_VECBASE_BCR`, and `ARC_REG_PERIBASE_BCR`: compile-time contract exported by this header.
- Included headers `soc/arc/arc_aux.h` and `soc/arc/timers.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is mostly declarative. Compile-time conditionals select endian-specific bitfield layouts, while helper predicates such as `is_isa_arcv2()` interpret the register-derived state. Runtime users consume the constants and structures but the header itself does not own a control loop.

## Dependencies
- Header dependencies: `soc/arc/arc_aux.h` and `soc/arc/timers.h`.
- Configuration coupling: `CONFIG_ISA_ARCOMPACT`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_ISA_ARCV2`.

## Integration Points
It is a foundational architecture header: CPU feature probing, MMU setup, interrupt handling, FPU handling, DSP support, and low-level debug code all rely on the constants and `struct bcr_*` layouts defined here.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCOMPACT`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_ISA_ARCV2`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
