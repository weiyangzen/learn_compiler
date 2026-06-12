# Research: sources/linux/drivers/net/ethernet/hisilicon/hip04_eth.c

## Purpose
Implements the Hisilicon P04/HI13X1 platform Ethernet MAC driver using PPE/GMAC registers, fixed-size TX/RX descriptor pools, NAPI RX, hrtimer-driven TX reclamation, PHY link adjustment, and ethtool TX coalescing controls.

## Important APIs/Data Structures
Defines `struct tx_desc`, `struct rx_desc`, and `struct hip04_priv`. Netdev ops include open, stop, start_xmit, set MAC, TX timeout, and address validation. Ettool ops expose driver info and TX coalescing. Platform probe/remove register the driver for `hisilicon,hip04-mac`.

## Control Flow
Probe maps registers, reads `port-handle`, configures syscon/PPE, connects PHY, initializes NAPI/timer/work, configures FIFO/MAC defaults, allocates rings, and registers the netdev. Open resets PPE, maps RX buffers, starts PHY/queue/MAC/interrupts/NAPI. TX maps skb data, fills a hardware descriptor, writes the descriptor address to hardware, advances the ring, and uses a coalescing timer or NAPI scheduling to reclaim descriptors. RX poll reclaims TX, consumes PPE RX count, builds skbs from RX fragments, validates descriptor length/error flags, refills buffers, and re-enables RX interrupts. Timeout work closes and reopens the device.

## Dependencies
Depends on platform device/OF, PHYLIB/OF MDIO, syscon regmap, DMA mapping, NAPI, hrtimer, and netdev queue/BQL helpers.

## Integration Points
Selected by `CONFIG_HIP04_ETH` and optionally affected by `CONFIG_HI13X1_GMAC` register/layout variants. Integrated with device tree `port-handle`, `phy-handle`, and PHY mode properties.

## Risks
The code has compile-time layout differences for HI13X1. TX/RX rings rely on memory barriers and hardware writeback clearing descriptor fields. Probe error paths after partial RX fragment allocation depend on cleanup correctness. Timeout recovery restarts the full MAC path from workqueue context.

## Test/Build Signals
Signals include OF probe success, PHY link changes, TX coalescing ethtool range validation, NAPI RX delivery, TX reclaim progress, and clean open/stop/remove on HIP04/HI13X1 configurations.
