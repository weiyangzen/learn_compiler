# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/regs.h

## Purpose

This header is the Chelsio T3 hardware register map and bitfield macro set used by the `cxgb3` driver. It gives symbolic names for MMIO register offsets, interrupt causes/enables, configuration fields, status fields, and per-block base addresses.

## Important APIs and Data Structures

- Register offset macros use `A_*` names, such as `A_SG_CONTROL`, `A_TP_RSS_CONFIG`, `A_MC5_DB_CONFIG`, and `A_XGM_TX_CTRL`.
- Bitfield macros use the common pattern `S_FIELD` for shift, `M_FIELD` for mask, `V_FIELD(x)` for encoding, `G_FIELD(x)` for decoding, and `F_FIELD` for one-bit flags.
- Major hardware blocks covered include SGE (`A_SG_*`), PCI-X/PCIe (`A_PCIX_*`, `A_PCIE_*`), debug/GPIO (`A_T3DBG_*`), MC7 memory controllers (`A_MC7_*` and base addresses), CIM (`A_CIM_*`), TP (`A_TP_*`), ULP RX/TX (`A_ULPRX_*`, `A_ULPTX_*`), PM, MPS, CPL switch, SMB/I2C/MI1/SF/PL, MC5 TCAM, and XGMAC.
- Interrupt-related macros include per-block `*_INT_ENABLE` and `*_INT_CAUSE` registers plus cause bits for parity, overflow, framing, DMA, MAC, MC5, and top-level PL interrupts.
- XGMAC register offsets and statistics registers provide the constants used for port-specific register access and ethtool register dumps.

## Control Flow

The header has no executable logic, but it drives control flow in consumers by determining which register bits are set, cleared, polled, or decoded. Examples include interrupt handlers checking `*_INT_CAUSE`, initialization code writing `*_CONFIG` fields, firmware/TP setup programming `A_TP_*`, MC5 initialization manipulating DBGI registers, and ethtool dumping selected register ranges.

## Dependencies

This file is standalone and does not include other headers. It depends on consumers using 32-bit MMIO accessors such as `t3_read_reg()`, `t3_write_reg()`, and `t3_set_reg_field()` from the driver core. The macros assume a fixed Chelsio T3 register layout.

## Integration Points

- `cxgb3_main.c` uses this map for interrupts, MAC controls, RSS, TP/ULP setup, firmware status, EEPROM/GPIO operations, and ethtool register collection.
- `cxgb3_offload.c` uses TP, ULP, PM, SGE, and MC7 register offsets to serve offload control requests.
- `mc5.c` uses MC5 DBGI, table-index, latency, and interrupt registers to initialize and monitor TCAM.
- Other local driver files outside this work item likely include this header for low-level adapter initialization and SGE/MAC helpers.

## Risks

- Register macros are high blast-radius: a bad offset or bit shift affects hardware programming directly and may cause DMA hangs, missed interrupts, or fatal parity paths.
- Some register offsets are reused depending on bus or port context, so consumers must choose the correct macro for chip mode/revision.
- Several fields have only encode macros and no decode macros; call sites must not accidentally compare encoded and unencoded values.
- Because this file is dense macro data, duplicate or misspelled field names can hide until a specific hardware path is built or exercised.

## Test and Build Signals

Build signals are broad because nearly every low-level T3 file includes this header. Runtime validation comes from successful PCI probe, firmware/TP initialization, interrupt enable/clear cycles, ethtool register dumps, MC5 initialization, SGE queue setup, MAC link up/down, and error injection or parity tests that confirm cause bits route to the intended handlers.
