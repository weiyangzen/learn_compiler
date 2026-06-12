# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_reg.h

## Purpose
Defines HIBMCGE hardware register offsets, bit masks, descriptor layouts, port modes, and RX parse/error enumerations.

## Important APIs/Data Structures
Major groups include device spec/message registers, MDIO registers, SGMII/GMAC registers, PCU/FIFO/interrupt/registers, `enum hbg_port_mode`, `struct hbg_tx_desc`, `struct hbg_rx_desc`, `enum hbg_l3_err_code`, `enum hbg_l4_err_code`, and `enum hbg_pkt_type_code`.

## Control Flow
No executable flow. The file supplies constants used by register read/write helpers and descriptor parsing/filling throughout the driver.

## Dependencies
Uses kernel `BIT` and `GENMASK` macros through including context. Consumers generally include it via `hbg_common.h` or `hbg_hw.h`.

## Integration Points
Referenced by hardware initialization, MDIO, IRQ dispatch, TX descriptor submission, RX descriptor validation, ethtool register dumps/stats, debugfs, diagnostics, and tracepoints.

## Risks
Any incorrect offset or mask can cause silent hardware misprogramming. The descriptor structures must match device DMA format, and bitfield names encode ABI assumptions with firmware/hardware.

## Test/Build Signals
Build catches missing masks but not semantic offset mistakes. Runtime signals include valid spec reads, functional MDIO/IRQ/TX/RX, sensible ethtool register dumps, and correct tracepoint decoded fields.
