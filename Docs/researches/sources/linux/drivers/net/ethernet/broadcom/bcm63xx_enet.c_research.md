# Research: sources/linux/drivers/net/ethernet/broadcom/bcm63xx_enet.c

## Purpose

`bcm63xx_enet.c` implements Broadcom BCM63xx Ethernet support for both standalone internal MAC devices (`bcm63xx_enet`) and integrated switch devices (`bcm63xx_enetsw`). It manages platform probing, shared register mapping, MAC/switch MMIO access, MDIO, DMA rings, NAPI RX/TX, PHY/link handling, ethtool statistics and configuration, multicast filters, switch port polling, and module registration of three platform drivers.

## Important APIs and Data Structures

- `struct bcm_enet_priv` from `bcm63xx_enet.h` is the private state for both MAC and switch modes, covering MMIO bases, IRQs, DMA rings, NAPI, RX/TX descriptor state, PHY/MII state, pause settings, MIB counters, clocks, platform device/netdev pointers, switch ports, and DMA variant parameters.
- `bcm_enet_ops` is the standalone MAC netdev API: open, stop, transmit, set MAC address, set RX mode, ioctl, and MTU change.
- `bcm_enetsw_ops` is the switch netdev API: open, stop, transmit, MTU change, and switch MDIO ioctl.
- `bcm_enet_ethtool_ops` and `bcm_enetsw_ethtool_ops` expose stats and ring settings; the MAC path also supports link settings, pause, and nway reset.
- `bcm_enet_gstrings_stats` and `bcm_enetsw_gstrings_stats` map ethtool names to netdev stats, private MIB fields, and hardware MIB registers.
- `bcm63xx_enet_shared_driver` maps the shared DMA register spaces required before MAC/switch probes can proceed.

## Control Flow

Module init registers three platform drivers: shared register mapper, standalone MAC, and switch. MAC and switch probes defer until shared register base 0 exists. Each probe allocates an Ethernet netdev, loads platform data, maps device-specific registers, enables clocks, initializes MTU-derived RX buffer sizes, adds NAPI, assigns netdev and ethtool ops, registers the netdev, and stores driver data.

The standalone MAC probe also preinitializes hardware for MDIO, registers an MII bus when a PHY is present, or calls platform MII configuration when no phylib PHY is used. Open connects the PHY when present, masks/request MAC/RX/TX IRQs, initializes perfect-match MAC filters, allocates coherent RX/TX descriptor rings and software arrays, fills RX buffers, programs DMA ring starts and state RAM, sets max frame lengths, burst lengths, FIFO thresholds, flow-control thresholds, enables MAC/DMA, enables MIB and DMA interrupts, enables NAPI, starts PHY or forced link, and starts the queue.

RX uses `bcm_enet_receive_queue`: it reads completed descriptors up to budget, validates SOP/EOP and error bits, either copies small packets below `copybreak` or builds an skb around the DMA fragment, updates stats, batches delivery through `netif_receive_skb_list`, decrements descriptor count, refills RX, and kicks DMA. TX uses `bcm_enet_start_xmit`: it pads switch packets below 64 bytes, maps skb data, fills the next descriptor with ESOP/APPEND_CRC/OWNER and wrap bits, updates BQL and stats, optionally kicks DMA, and stops the queue when no descriptors remain. `bcm_enet_tx_reclaim` releases completed TX descriptors from NAPI or forced stop.

Interrupt flow masks DMA interrupts and schedules NAPI; NAPI acknowledges RX/TX DMA interrupts, reclaims TX, processes RX under `rx_lock`, completes when under budget, and reenables interrupts. MAC MIB interrupts are masked and deferred to a workqueue, where counters are read under a mutex and the interrupt is reenabled.

Switch open follows a parallel DMA setup but initializes switch-specific port override registers, resets switch MIBs, forces the CPU port up, enables forwarding and jumbo support, starts carrier immediately, applies bypass-link port overrides, and starts a timer that polls port PHY state through switch MDIO. Switch stop deletes the poll timer, disables DMA, reclaims TX, frees rings, and releases IRQs.

## Dependencies

This file depends on Linux netdev, NAPI, ethtool, phylib, MII, platform device, clock, DMA mapping, interrupt, timer, workqueue, mutex, CRC, VLAN, and skb fragment APIs. It includes platform definitions from `<bcm63xx_dev_enet.h>` and hardware register/DMA definitions from `bcm63xx_enet.h`, which itself pulls in BCM63xx register, I/O, and IUDMA headers.

## Integration Points

- Platform data supplies MAC address, PHY presence/address/interrupts, internal/external MII selection, forced link and pause defaults, DMA channel masks, DMA channel width, SRAM availability, descriptor shift, and switch port configuration.
- Shared platform driver maps common DMA register windows used by both MAC and switch instances.
- Phylib integration is used for standalone MACs with a PHY; generic MII ioctls cover forced/no-PHY and switch MDIO paths.
- Clock framework controls MAC, switch, and internal PHY clocks.
- Ettool reads self-clearing MAC MIB counters through deferred and synchronous paths and reads switch MIB counters directly.
- Switch port polling integrates MII link state with port override and port control registers.

## Risks

- The file supports multiple DMA hardware variants (`dma_has_sram`, channel width, descriptor shift, interrupt masks), so descriptor bit placement and register choice must stay aligned with platform data.
- RX allocation failure arms a retry timer; races with NAPI/stop are managed by `rx_lock` and timer deletion and require careful ordering.
- MAC and switch paths share RX/TX helpers but differ in descriptor error interpretation, padding, MIB mapping, and port/link handling.
- Ring parameter changes stop and reopen devices; partial reopen failure can close the netdev and leave user-visible downtime.
- MIB counters are self-clearing on the MAC path, so concurrent ethtool and interrupt work must remain serialized by `mib_update_lock`.
- Platform data is trusted heavily; wrong DMA channel masks or PHY IDs can produce non-obvious data path or link failures.
- In the listed source, `bcm_enet_refill_rx` contains a duplicated `if (likely(napi_mode))` line, which is suspicious and worth checking in compilation context.

## Test and Build Signals

Build signals include successful compilation of `bcm63xx_enet.o` with BCM63xx platform headers, no missing register macros, and correct platform-driver symbol visibility for `bcm63xx_enet_shared_driver`. Runtime signals include shared-resource probe before MAC/switch probe, clock enable success, MDIO reads, PHY attach or forced link, IRQ acquisition, RX/TX DMA packet flow, RX refill timer behavior under memory pressure, ethtool stats/ring/pause/link operations, MAC MIB overflow workqueue execution, switch port link polling, and clean stop/remove freeing all DMA buffers and IRQs.
