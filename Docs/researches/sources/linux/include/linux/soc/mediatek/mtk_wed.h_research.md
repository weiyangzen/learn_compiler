# Research: sources/linux/include/linux/soc/mediatek/mtk_wed.h

## Purpose
Defines the MediaTek Wireless Ethernet Dispatch integration API between WLAN drivers, Ethernet/PPE offload, DMA rings, and WED firmware operations.

## Important APIs/Data Structures
Constants define TX/RX/page queue counts and firmware command IDs. `struct mtk_wed_ring`, `struct mtk_wed_bm_desc`, `struct mtk_wed_wo_rx_stats`, and `struct mtk_wed_buf` describe ring and buffer resources. `struct mtk_wed_device` stores runtime state, rings, buffers, RRO state, and WLAN callbacks/configuration. `struct mtk_wed_ops` contains attach, ring setup, messaging, detach, PPE check, start/stop/reset, register access, IRQ, TC, and RRO callbacks.

## Control Flow
A WLAN driver fills the `wlan` substructure, calls `mtk_wed_device_attach()`, then uses macro wrappers to set up rings, start/stop hardware, handle IRQs, update firmware messages, and detach. Disabled builds make the device inactive and return stub errors.

## Dependencies
Depends on RCU, regmap, PCI/platform devices, SKBs, netdevice TC setup, and `CONFIG_NET_MEDIATEK_SOC_WED`.

## Integration Points
This is the main contract between MediaTek WED hardware and wireless drivers, especially for WDMA/WPDMA ring sharing, PPE flow checks, HW RRO, and firmware command exchange.

## Risks
Macro wrappers assume attach installed valid ops. Ring sizes, DMA addresses, token ranges, and bit indexes must match WLAN hardware. RCU attach failure must leave `ops` cleared.

## Test/Build Signals
Build signals include WED-enabled and disabled configs. Runtime signals include attach, ring setup, start/stop, IRQ mask handling, TC offload setup, PPE checks, and clean detach/reset under traffic.
