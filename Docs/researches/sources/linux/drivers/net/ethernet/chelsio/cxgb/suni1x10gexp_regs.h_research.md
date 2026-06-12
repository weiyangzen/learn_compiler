# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/suni1x10gexp_regs.h

## Purpose

`suni1x10gexp_regs.h` is a register and bit-mask map for the PMC/Sierra S/UNI-1x10GE-XP device used by the T1 10GbE MAC/PHY path. It gives driver code symbolic names for top-level control, MDIO, SERDES, RX/TX 10G MAC blocks, OAM, MSTAT counters, PL4 interfaces, FIFO blocks, and interrupt/status fields.

## Important APIs/data structures

The file defines register address constants such as `SUNI1x10GEXP_REG_IDENTIFICATION`, `SUNI1x10GEXP_REG_MDIO_COMMAND`, `SUNI1x10GEXP_REG_RXXG_CONFIG_1`, `SUNI1x10GEXP_REG_MSTAT_CONTROL`, and many TX/RX, OAM, FIFO, and PL4 registers. Address helper macros include `mSUNI1x10GEXP_MAC_FILTER_OFFSET`, `mSUNI1x10GEXP_MAC_VID_FILTER_OFFSET`, `mSUNI1x10GEXP_MSTAT_COUNT_OFFSET`, and register helper macros for exact-match filters and MSTAT counters.

Bit definitions follow a consistent `SUNI1x10GEXP_BITMSK_*` and `SUNI1x10GEXP_BITOFF_*` naming scheme for control bits, interrupt enables/status bits, MDIO fields, RXXG/TXXG frame handling, XAUI/SERDES alarms, OAM behavior, and PL4/FIFO thresholds.

## Control flow

This header has no executable control flow. Its control-flow significance is in the sequences that include it: device drivers can reset/configure blocks, enable interrupts, read status, snapshot counters, and program filters using the symbolic constants rather than hard-coded addresses.

## Dependencies

The file is self-contained and protected by `_CXGB_SUNI1x10GEXP_REGS_H_`. It does not include other headers. Its consumers are expected to provide the bus access mechanism and any register read/write helpers.

## Integration points

The register map integrates with PM3393/SUNI MAC-PHY code in the `cxgb` driver. It supports exact-match MAC/VLAN filters, multicast hash filters, MSTAT counter reads, MDIO transactions, SERDES/XAUI diagnostics, RX/TX MAC setup, PL4 interface setup, and top-level interrupt demultiplexing.

## Risks

The file is large and generated-style, so copy/paste mistakes in addresses or masks would be difficult to detect at compile time. Some helpers compute addresses from IDs and assume callers pass valid filter or counter indexes. Bit-mask/offset pairs must match hardware documentation exactly; wrong masks can silently alter unrelated register fields. Because this is a pure header, unused definitions may drift from actual supported driver behavior.

## Test/build signals

Build validation is mostly compile-time: including the header should not introduce type dependencies or macro conflicts. Runtime validation requires hardware-level tests that read identification/revision registers, configure MDIO, enable/clear interrupts, program address filters, snapshot MSTAT counters, and verify RX/TX behavior through the PM3393/SUNI path.
