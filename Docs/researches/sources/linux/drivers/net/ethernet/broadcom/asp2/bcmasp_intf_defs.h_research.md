# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/bcmasp_intf_defs.h

## Purpose

`bcmasp_intf_defs.h` defines per-interface ASP 2.0 register offsets, bit fields, and ring sizing constants. It is the hardware layout companion to `bcmasp.h` and is used mainly by interface and ethtool code to program UniMAC, RGMII/EPHY, TX SPB, RX EDPKT, pause control, and MIB/statistics registers.

## Important APIs/data structures

The file is macro-only. Offset macros derive register block bases from `struct bcmasp_intf` fields: `UMC_OFFSET(intf)` uses the port, `RGMII_OFFSET(intf)` uses the port, and TX/RX DMA/control offsets use the channel. Key register groups include `UMC_CMD`, station MAC registers, frame length, EEE, pause, MIB counters, magic-packet detection, `UMAC2FB_CFG`, RGMII EPHY/OOB/port/LED controls, TX SPB DMA/control/top, TX EPKT core, TX pause control, RX EDPKT DMA/config/ring-buffer registers, and RX SPB blocks.

The shared ring sizing constants are `NUM_4K_BUFFERS`, `RING_BUFFER_SIZE`, `DESC_RING_COUNT`, `DESC_SIZE`, and `DESC_RING_SIZE`.

## Control flow

`bcmasp_intf.c` uses these macros during resource mapping, hardware enable/disable, MAC reset/init, TX/RX ring initialization, PHY mode control, EPHY power control, TX FIFO flush, RX port flush, and link-speed programming. `bcmasp_ethtool.c` uses UniMAC MIB counter offsets for standard MAC, RMON, and control statistics.

## Dependencies

The macros depend on kernel bit helpers such as `BIT` and `GENMASK` being available through including files. They assume the caller passes a valid `struct bcmasp_intf *` with initialized `port` and `channel` fields.

## Integration points

This header is included by all three ASP implementation files. `bcmasp.c` uses flush-mask definitions through `bcmasp.h` and this header; `bcmasp_intf.c` maps resource pointers from the offsets and programs the hardware; `bcmasp_ethtool.c` maps statistics to UniMAC counters. The constants form the low-level ABI between the driver and ASP hardware.

## Risks

Offset formulas encode hardware version assumptions, and some version adjustment is done elsewhere through `rx_ctrl_offset` and `tx_chan_offset`. Incorrect channel or port values from device tree will point the driver at the wrong register blocks. Ring sizing constants are coupled to RX streaming mode and descriptor size; changing them requires auditing DMA allocation, pointer wrap logic, hardware valid/read register conventions, and page-pool sizing.

## Test/build signals

Build validation is indirect through ASP source compilation. Runtime signals include correct per-port link setup, functioning TX/RX rings, valid ethtool hardware counters, EPHY power transitions, pause/EEE behavior, and absence of DMA ring stalls. Device-tree configurations with multiple ports and different channels are especially useful for catching bad offset formulas.
