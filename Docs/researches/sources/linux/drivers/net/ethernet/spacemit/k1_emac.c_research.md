# Research: sources/linux/drivers/net/ethernet/spacemit/k1_emac.c

## Purpose
This file implements the SpacemiT K1 Ethernet MAC platform driver. It handles MMIO register access, APMU syscon interface mode and delay-line programming, descriptor ring allocation, DMA TX/RX, NAPI polling, MDIO/PHY integration, ethtool statistics, runtime/system PM, and netdev registration.

## Important APIs/Data Structures
The netdev API is `emac_netdev_ops`, with open/stop, `emac_start_xmit`, MAC address changes, PHY ioctl, MTU changes, TX timeout recovery, RX mode changes, and stats64 reporting. `emac_ethtool_ops` exposes PHY link settings, register dumps, RMON/MAC/pause stats, and driver-specific RX FIFO counters.

`struct emac_priv` owns MMIO base, DMA buffer size, TX/RX rings, netdev/NAPI/platform pointers, clocks, APMU regmap offset, IRQ, PHY interface, hardware stats plus saved offsets, TX coalescing state, timers, delay settings, and a stats lock. `struct emac_desc_ring` tracks coherent descriptor memory plus per-descriptor SKB/DMA metadata. `struct emac_desc` is the hardware descriptor defined in the local header.

## Control Flow
Probe allocates an etherdev, configures features and MTU limits, parses DT resources and MAC/delay properties, enables runtime PM, gets the bus clock and reset, registers fixed-link if needed, initializes software timers/work, registers MDIO, registers the netdev, and adds NAPI.

Open allocates coherent TX/RX descriptor rings and calls `emac_up`. Bring-up powers the device, connects the PHY, initializes hardware thresholds and DMA, programs the MAC address, configures TX/RX base addresses, fills RX descriptors, starts PHY, requests IRQ, enables DMA interrupts, enables NAPI, starts the queue, and starts stats polling. The ISR acknowledges DMA events and schedules NAPI; NAPI cleans TX then RX and reenables interrupts when done. Stop performs the reverse and saves hardware counter offsets before freeing rings.

## Dependencies
The file depends on platform resources, OF, syscon/regmap, clocks, resets, runtime PM, DMA mapping, phylib/of_mdio, netdev/NAPI, ethtool, timers, workqueues, and the register/descriptor definitions in `k1_emac.h`.

## Integration Points
The compatible string is `spacemit,k1-emac`. DT must provide MMIO, IRQ, `spacemit,apmu`, PHY information or fixed-link, and optional `tx-internal-delay-ps`/`rx-internal-delay-ps`. The driver exposes the standard Linux netdev, MDIO, phylib, ethtool, and PM interfaces.

## Risks
There are visible code hazards worth testing: `emac_enable_interrupt` declares `u32 val` twice, and `emac_rx_clean_desc` contains a duplicated `break`, both of which are build/style signals. Descriptor DMA addresses are written through 32-bit fields despite DMA configuration using 64-bit mode. TX mapping error unwind only frees descriptors between old and current head and must keep ring metadata consistent. Stats reads can time out when PHY reference clocks stop, so callers rely on link/running checks. `pm_runtime_get_sync` return values are not checked. Suspend/resume calls `emac_stop`/`emac_open` directly and must preserve queue/device attach state.

## Test/Build Signals
Build with `CONFIG_SPACEMIT_K1_EMAC` should catch duplicate declarations and unreachable duplicate statements. Runtime validation should cover probe with random and DT MAC addresses, MDIO/fixed-link paths, RMII/RGMII delay-line programming, MTU changes while stopped, SG TX with fragments, RX ring refill after allocation failure, TX timeout reset, ethtool register/stat queries, multicast and promiscuous modes, link up/down stat polling, and suspend/resume while running and stopped.
