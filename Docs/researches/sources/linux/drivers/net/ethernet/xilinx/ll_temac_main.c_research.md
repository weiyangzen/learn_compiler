# Research: sources/linux/drivers/net/ethernet/xilinx/ll_temac_main.c

## Purpose
This file implements the Xilinx LL TEMAC Ethernet driver core: register access, LocalLink DMA descriptor rings, MAC option programming, TX/RX data paths, PHY connection, interrupts, ethtool controls, sysfs register dumping, and platform/OF probe/remove.

## Important APIs/Data Structures
- Indirect register API exported to MDIO: `temac_indirect_busywait()`, `temac_indirect_in32()`, `temac_indirect_in32_locked()`, `temac_indirect_out32()`, and `temac_indirect_out32_locked()`.
- DMA setup: endian/DCR accessors, `temac_dma_bd_init()`, and `temac_dma_bd_release()`.
- MAC/netdev hooks: `temac_device_reset()`, `temac_adjust_link()`, `temac_start_xmit()`, `ll_temac_recv()`, `temac_open()`, and `temac_stop()`.
- IRQ handlers: `ll_temac_tx_irq()` and `ll_temac_rx_irq()`.
- User controls: `temac_netdev_ops`, `temac_ethtool_ops`, and the read-only `llink_regs` sysfs attribute.
- Platform lifecycle: `temac_probe()`, `temac_remove()`, `temac_of_match`, and `temac_driver`.

## Control Flow
Probe allocates a netdev, initializes `struct temac_local`, chooses endian-specific TEMAC and DMA accessors, maps TEMAC and DMA registers from platform data or device tree, reads checksum capability, sets coalescing defaults, finds DMA IRQs, initializes the MAC address, registers MDIO, records PHY information, creates sysfs attributes, and registers the netdev. Open connects/starts the PHY if present, resets MAC and DMA, allocates descriptors, and requests TX/RX IRQs. TX maps skb fragments into descriptors and advances the DMA tail pointer; TX IRQ completion unmaps/free skbs and wakes the queue. RX IRQ calls `ll_temac_recv()`, which processes completed descriptors, hands skbs to the network stack, refills descriptors, and schedules delayed restart work if buffers run low.

## Dependencies
- Linux netdevice, PHY/OF MDIO, platform, DMA mapping, interrupt, workqueue, ethtool, sysfs, and optional PowerPC DCR APIs.
- Local register/state definitions from `ll_temac.h`.
- Platform data type `struct ll_temac_platform_data` for non-OF users.

## Integration Points
- Built with `ll_temac_mdio.c` as the `ll_temac` composite object.
- Uses `temac_mdio_setup()`/`temac_mdio_teardown()` for PHY bus registration.
- Connects to PHYLIB via `of_phy_connect()` or `phy_connect()` and updates MAC speed/duplex in `temac_adjust_link()`.
- Exposes DMA registers through sysfs and ring/coalescing settings through ethtool.

## Risks
- This snapshot contains apparent duplicate function-parameter text in `ll_temac_ethtools_set_coalesce()`, which is a build blocker unless corrected elsewhere.
- Indirect register accesses can time out and are shared with MDIO; lock misuse can corrupt MAC/MDIO transactions.
- Descriptor and SKB ownership is complex across DMA, IRQ, delayed work, and network stack handoff.
- TX/RX checksum support is noted as TODO/limited; enabling features without matching hardware validation is risky.
- Resource paths mix devm-managed allocations with manual IRQ, sysfs, PHY node, and MDIO teardown.

## Test/Build Signals
- Build requires `CONFIG_XILINX_LL_TEMAC`, PHYLIB, and the listed kernel APIs.
- Runtime signals include successful DMA IRQ discovery, MDIO bus registration, PHY link changes updating speed, TX completion interrupts, RX packet delivery, ethtool ring/coalesce changes while down, sysfs `llink_regs` reads, and clean open/stop cycles.
