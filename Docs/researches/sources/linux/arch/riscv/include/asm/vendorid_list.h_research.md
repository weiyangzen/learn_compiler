# Research: sources/linux/arch/riscv/include/asm/vendorid_list.h

## Purpose
Declares vendor-specific RISC-V extension metadata used to specialize behavior for `vendorid_list.h`.

## Important APIs/Data Structures
- Notable constants or macros include `ASM_VENDOR_LIST_H`, `ANDES_VENDOR_ID`, `MICROCHIP_VENDOR_ID`, `MIPS_VENDOR_ID`, `SIFIVE_VENDOR_ID`, `THEAD_VENDOR_ID`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.

## Integration Points
Feeds the vendor-extension plumbing used by errata patching, feature discovery, and hwprobe reporting. The neighboring `alternative.c`, vendor extension code, and user-visible feature export paths consume it.

## Risks
Vendor extension wiring is easy to get wrong because ids, bit assignments, and errata applicability must all match hardware precisely. A mistake can expose nonexistent features or skip mandatory workarounds.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
