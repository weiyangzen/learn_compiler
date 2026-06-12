# Research: sources/linux/arch/riscv/include/asm/fixmap.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `__set_fixmap`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__set_fixmap`.
- Important data shapes include enums `enum fixed_addresses`.
- Notable macros/constants: `_ASM_RISCV_FIXMAP_H`, `NR_FIX_BTMAPS`, `FIX_BTMAPS_SLOTS`, `TOTAL_FIX_BTMAPS`, `__early_set_fixmap`, `__late_set_fixmap`, `__late_clear_fixmap`.

## Control Flow
This file exposes behavior through helpers such as `__set_fixmap`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_FIXMAP_H, ifdef  CONFIG_MMU.

## Dependencies
- Direct includes: `linux/kernel.h`, `linux/sizes.h`, `linux/pgtable.h`, `asm/page.h`, `asm-generic/fixmap.h`.
- Important build-time gates: `CONFIG_MMU`.

## Integration Points
Integration happens through callers of `__set_fixmap`; neighbor headers such as `linux/kernel.h`, `linux/sizes.h`, `linux/pgtable.h`, `asm/page.h`, `asm-generic/fixmap.h`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__set_fixmap`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
