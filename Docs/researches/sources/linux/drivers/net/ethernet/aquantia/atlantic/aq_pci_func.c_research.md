# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.c

## Purpose
`aq_pci_func.c` binds Atlantic devices to the Linux PCI subsystem. It identifies supported Aquantia/Marvell PCI IDs, selects the matching hardware ops and capabilities table, enables PCI/DMA/MMIO resources, allocates IRQ vectors, creates the netdev/NIC object, and implements remove, shutdown, suspend, and resume flows.

## Important APIs/Data Structures
- `aq_pci_tbl[]` lists supported PCI device IDs for legacy AQC10x/D10x, S variants, and AQC113/AQC114/AQC115/AQC116 generation devices.
- `hw_atl_boards[]` maps device ID and revision to `aq_hw_ops` plus `aq_hw_caps_s`; A0, B0/B1, and ATL2 hardware families are selected here.
- `aq_pci_probe_get_hw_by_id()` validates vendor/device/revision and returns hardware capability contracts.
- `aq_pci_func_alloc_irq()`, `aq_pci_func_free_irqs()`, and `aq_pci_func_get_irq_type()` provide IRQ allocation and type detection to the NIC layer.
- The static `pci_driver aq_pci_driver` supplies probe/remove/shutdown and PM callbacks.

## Control Flow
`aq_pci_probe()` enables the PCI device, initializes DMA masks and BAR ownership, allocates a netdev through `aq_ndev_alloc()`, stores `aq_nic_s` as driver data, initializes firmware-request mutex state, selects hardware ops/caps, allocates `aq_hw_s` and optional private hardware data, ioremaps a memory BAR, allocates interrupt vectors including service/PTP slots, starts NIC config, initializes netdev features, and registers the netdev. Error paths unwind in reverse order.

`aq_pci_remove()` unregisters the netdev, clears RX NFC rules, frees optional MACsec, vectors, IRQ vectors, MMIO, hardware allocations, PCI regions, and netdev memory. Shutdown calls `aq_nic_shutdown()`, disables PCI, and optionally arms wake from D3 for poweroff. PM suspend detaches the netdev, stops queues and running NIC state, deinitializes hardware, and sets power; resume restores D0 state and reopens the NIC if it had been running.

## Dependencies
It depends on Linux PCI, interrupt, module, PM, and netdev APIs. Local dependencies include `aq_main.h`, `aq_nic.h`, `aq_vec.h`, `aq_hw.h`, `aq_pci_func.h`, A0/B0/ATL2 hardware headers, `aq_filters.h`, `aq_drvinfo.h`, and optional `aq_macsec.h`.

## Integration Points
This file is the entry and exit point for the driver. It passes selected `aq_hw_ops` and `aq_hw_caps_s` to the NIC layer, provides IRQ allocation used by `aq_nic_start()` and PTP setup, and calls NIC lifecycle functions during probe, PM, shutdown, and remove. Hardware tables in `hw_atl_a0.h`, `hw_atl_b0.h`, and ATL2 headers are consumed here.

## Risks
- The board-revision table must stay synchronized with `aq_pci_tbl[]`; a supported PCI ID without a matching board row fails probe.
- IRQ vector arithmetic reserves service and PTP vectors; off-by-one mistakes can collide link/PTP/vector IRQs.
- BAR selection accepts the first memory BAR longer than 24 bytes; unusual PCI resource layouts need correct flags and length.
- Error unwinding must match allocation order, especially for `aq_hw->priv`, MMIO, IRQ vectors, and netdev state.

## Test/Build Signals
Build coverage should include CONFIG_PM enabled/disabled, MACsec enabled/disabled, and hardware families from A0/B0/ATL2 headers. Runtime probe/remove tests should verify DMA mask fallback, MMIO mapping, IRQ vector count negotiation, netdev registration, clean remove after partial probe failures, suspend/resume while running and stopped, and shutdown wake-on-LAN behavior.
