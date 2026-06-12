# Research: sources/linux/drivers/net/ethernet/broadcom/bgmac.c

## Purpose
This file provides the bus-independent Broadcom GMAC Ethernet implementation shared by BCMA and platform front-ends. It owns DMA descriptor allocation and operation, RX/TX packet handling, MAC reset/init, interrupt and NAPI flow, netdevice and ethtool operations, PHY link adjustment, and exported helper APIs for bus-specific wrappers.

## Important APIs/Data Structures
- Exported common lifecycle APIs include `bgmac_alloc()`, `bgmac_enet_probe()`, `bgmac_enet_remove()`, `bgmac_enet_suspend()`, and `bgmac_enet_resume()`.
- Exported PHY helpers include `bgmac_adjust_link()` and `bgmac_phy_connect_direct()`.
- `bgmac_dma_ring`, `bgmac_dma_desc`, `bgmac_slot_info`, and `bgmac_rx_header` define the DMA ring and buffer model.
- `bgmac_netdev_ops` implements open, stop, transmit, RX mode, MAC address changes, PHY ioctl, and MTU changes.
- `bgmac_ethtool_ops` exposes MIB-backed stats, driver info, and PHY link settings.

## Control Flow
The bus wrapper allocates a `bgmac`, fills bus-specific callbacks, and calls `bgmac_enet_probe()`. Probe validates or randomizes the MAC address, enables clocks, masks interrupts, resets the chip, allocates DMA rings, adds NAPI, connects the PHY, sets offload features, and registers the netdevice. Opening resets the chip, initializes DMA rings and RX buffers, initializes the MAC, requests the IRQ, enables NAPI, starts PHY, and starts the queue. Interrupts mask further events and schedule NAPI; polling acknowledges status, frees TX completions, receives RX packets, and re-enables interrupts when the budget is not exhausted. Stop and suspend disable queueing, PHY, interrupts, DMA, and hardware state; resume reinitializes DMA and MAC state before restarting traffic.

## Dependencies
- Depends on callbacks supplied in `struct bgmac` by `bgmac-bcma.c` or `bgmac-platform.c` for register, IDM, clock, chipcommon, bus-clock, common-core, and PHY operations.
- Uses Linux DMA mapping, netdevice, NAPI, interrupt, ethtool, phylib, fixed PHY, DSA include availability, and BCM47xx NVRAM helpers.
- Uses register definitions and feature flags from `bgmac.h`.

## Integration Points
- Exported symbols are consumed by both BCMA and platform front-ends.
- Integrates with phylib for link state, pause/speed settings, and fixed PHY fallback.
- Integrates with ethtool through hardware MIB register reads.
- Integrates with platform/BCMA reset and clock behavior through `feature_flags` and operation callbacks.

## Risks
- DMA ring index semantics are subtle: `end` points to the first unread slot for hardware, while `start` tracks software consumption.
- RX uses poisoned headers to detect DMA failures; false positives or missed poisoning can cause packet drops or hidden corruption.
- The TX mapping error unwind path spans head and fragmented buffers and must match how descriptors were filled.
- Reset and speed programming are heavily feature-flag driven and depend on chip-specific setup from the front-end.
- Only TX/RX ring 0 is used for traffic in the current netdevice path, despite multiple ring structures.

## Test/Build Signals
- Build coverage requires both `bgmac.h` and at least one bus front-end selecting the common object.
- Runtime signals include successful DMA allocation, IRQ request, PHY connection, `register_netdev()`, clean NAPI polling, valid ethtool stats, and stable suspend/resume.
- Traffic tests should cover fragmented TX SKBs, RX under load, queue stop/wakeup, MTU changes, MAC address changes, and link speed transitions.
