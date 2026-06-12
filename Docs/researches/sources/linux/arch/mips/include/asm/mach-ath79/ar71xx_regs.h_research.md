# Research: sources/linux/arch/mips/include/asm/mach-ath79/ar71xx_regs.h

## Purpose
This header is the register map for the ATH79 family. It defines physical base addresses, MMIO block sizes, register offsets, and bit fields for DDR, PLL, USB, reset, PCI/PCIe, GMAC, WMAC, NFC, and bootstrap/reset logic across AR71xx, AR724x, AR913x, AR933x, AR934x, QCA953x, QCA955x, and QCA956x variants.

## Important APIs/Data Structures
There are no functions or structs here; the API is the macro namespace. The most important groups are SoC MMIO base/size pairs, DDR flush register offsets, PLL configuration fields, reset register offsets and reset bits, bootstrap bits, and interrupt-status bit masks such as `MISC_INT_*` and `AR934X_PCIE_WMAC_INT_*`.

## Control Flow
Control flow is indirect and data-driven. Platform code selects the right base address and register definitions for the detected SoC, maps the MMIO window, then uses these constants to sequence initialization: configure clocks through PLL registers, flush DDR write buffers, inspect bootstrap pins, and assert/deassert module reset bits.

## Dependencies
The header depends on `linux/types.h`, `linux/io.h`, and `linux/bitops.h` for integer types, MMIO access conventions, and `BIT()` encoding. It is meant to pair with code that performs raw register access and with SoC detection helpers that pick the correct macro set.

## Integration Points
It integrates with board and clock code through PLL fields, with reset/restart code through `*_RESET_*` bits, with interrupt code through misc/PCI/WMAC status definitions, and with device drivers through block base addresses for Ethernet, USB, WMAC, NFC, and PCIe. `ath79.h` is the companion contract that exposes the MMIO helper functions using these offsets.

## Risks
The main risk is silent misuse of the wrong SoC-specific macro set because many blocks share names but not identical register layouts or bit meanings. Another risk is that some definitions cover hidden or bootstrap-sensitive registers, so writes at the wrong time can destabilize clocks, memory, or reset topology.

## Test/Build Signals
This is a header-only contract, so build health is mostly compile-time: users must resolve `BIT()` and MMIO types. Runtime validation signals are successful clock bring-up, correct peripheral reset behavior, and expected interrupt/bootstrap decoding; there are no self-tests in the header itself.
