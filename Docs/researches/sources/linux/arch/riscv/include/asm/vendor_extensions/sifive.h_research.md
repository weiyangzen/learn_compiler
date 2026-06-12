# Research: sources/linux/arch/riscv/include/asm/vendor_extensions/sifive.h

## Purpose
Declares vendor-specific RISC-V extension metadata used to specialize behavior for `sifive.h`.

## Important APIs/Data Structures
- Key types or ABI containers include `struct riscv_isa_vendor_ext_data_list`.
- Notable constants or macros include `_ASM_RISCV_VENDOR_EXTENSIONS_SIFIVE_H`, `RISCV_ISA_VENDOR_EXT_XSFVQMACCDOD`, `RISCV_ISA_VENDOR_EXT_XSFVQMACCQOQ`, `RISCV_ISA_VENDOR_EXT_XSFVFNRCLIPXFQF`, `RISCV_ISA_VENDOR_EXT_XSFVFWMACCQQQ`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `asm/vendor_extensions.h`, `linux/types.h`.

## Integration Points
Feeds the vendor-extension plumbing used by errata patching, feature discovery, and hwprobe reporting. The neighboring `alternative.c`, vendor extension code, and user-visible feature export paths consume it.

## Risks
Vendor extension wiring is easy to get wrong because ids, bit assignments, and errata applicability must all match hardware precisely. A mistake can expose nonexistent features or skip mandatory workarounds.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
