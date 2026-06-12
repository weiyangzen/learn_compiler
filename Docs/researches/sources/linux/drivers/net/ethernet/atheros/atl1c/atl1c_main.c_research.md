# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/atl1c_main.c

## Purpose

`atl1c_main.c` is the core implementation of the `atl1c` PCI Ethernet driver. It registers the PCI driver, probes and removes devices, initializes the netdevice, manages adapter state, allocates and programs DMA descriptor rings, handles interrupts and NAPI polling, implements TX/RX packet paths, manages link-change work, supports suspend/resume and PCI error recovery, and wires netdev operations.

It is the runtime coordinator that calls hardware helpers from `atl1c_hw.c` and installs ethtool support from `atl1c_ethtool.c`.

## Important APIs/Data Structures

Important static/global data:

- `atl1c_driver_name`: driver name string.
- `atl1c_pci_tbl`: supported PCI IDs for Attansic/Atheros L1C/L2C/L2C_B/L2C_B2/L1D/L1D_2.
- `struct atl1c_qregs` and `atl1c_qregs[]`: per-queue register map for TPD/RFD/RRD addresses, producer/consumer indices, and interrupt bits.
- `atl1c_netdev_ops`: netdev method table.
- `atl1c_err_handler`: PCI error recovery callbacks.
- `atl1c_driver`: PCI driver object.

Important functions include probe/remove (`atl1c_probe()`, `atl1c_remove()`), open/close (`atl1c_open()`, `atl1c_close()`), up/down (`atl1c_up()`, `atl1c_down()`), reset/configure (`atl1c_reset_pcie()`, `atl1c_reset_mac()`, `atl1c_configure()`), ring management (`atl1c_setup_ring_resources()`, `atl1c_free_ring_resources()`, `atl1c_configure_des_ring()`), interrupt/NAPI (`atl1c_intr()`, `atl1c_clean_rx()`, `atl1c_clean_tx()`), TX (`atl1c_xmit_frame()`, `atl1c_tso_csum()`, `atl1c_tx_map()`), RX buffer refill/cleanup, link work, MTU/features, ioctl/MII, suspend/resume, and PCI AER recovery.

## Control Flow

Probe flow enables the PCI device, forces 32-bit coherent DMA because the hardware has a shared high-address register, requests regions, maps BAR0, detects NIC type, allocates a multi-queue netdev for MT devices, initializes netdev ops and ethtool, sets up adapter fields, MII callbacks, threaded netdev mode, NAPI objects, timers, software defaults, max MTU, PCIe/PHY/MAC reset, PHY init, MAC address read/programming, workqueue, and `register_netdev()`.

Open flow allocates coherent ring memory and buffer metadata, configures hardware, requests MSI or shared IRQ, checks link, enables NAPI, unmasks interrupts, and starts the TX queue. Close/down flow cancels work/timers, disables NAPI and IRQs, frees IRQ/MSI, disables ASPM, resets MAC, resets rings, and frees coherent resources.

Configuration flow initializes ring indices, programs multicast and VLAN mode, allocates RX buffers, writes descriptor base addresses and ring sizes, configures TX/RX queue controls, interrupt moderation, SMB/stat timers, MTU, DMA ordering, and loads hardware pointers.

Interrupt flow reads ISR, masks with `hw->intr_mask`, acknowledges events, clears PHY interrupt state, schedules per-queue NAPI for RX/TX packet bits while masking those queue bits, schedules reset work on error bits, warns on overflow, and schedules link-change work on PHY/manual events.

RX NAPI flow checks carrier, reads RRD ownership, validates RFD count and error bits, unmaps the corresponding RFD buffer, trims FCS, sets protocol, handles checksum/VLAN metadata, passes the skb to GRO, replenishes RX buffers, completes NAPI, and unmasks the queue interrupt.

TX flow checks descriptor availability, prepares TSO/checksum/VLAN descriptor fields, maps skb head/frags to DMA descriptors, marks EOP on the final descriptor, stores the skb for completion, updates BQL, and rings the producer doorbell. Completion unmaps descriptors, consumes skbs, updates BQL, and wakes stopped TX queues.

## Dependencies

The file includes `atl1c.h`, which brings in Linux networking, PCI, DMA, NAPI, ethtool, MII, workqueue, timer, checksum, descriptor, register, and helper definitions.

It depends on hardware helper functions from `atl1c_hw.c` for PHY, MAC address, EEPROM-derived MAC, multicast hashing, link status/speed, autonegotiation, power saving, and post-link-change tuning. It depends on `atl1c_set_ethtool_ops()` from `atl1c_ethtool.c`.

Kernel dependencies include PCI core, DMA API, NAPI, netdev queues/BQL, SKB/GSO/checksum APIs, VLAN hardware acceleration APIs, MII ioctl support, PM sleep helpers, and PCI error recovery.

## Integration Points

This file integrates the driver with:

- PCI core through `module_pci_driver()`, device ID table, probe/remove/shutdown, PM ops, and error handlers.
- Linux networking through `net_device_ops`, NAPI, TX queues, stats, MTU/features, VLAN, MII ioctl, and netpoll.
- Hardware layer through `struct atl1c_hw` and `atl1c_hw.c` helpers.
- Userspace tooling through ethtool installation and netdev stats.
- Power management through suspend/resume, WOL state, PCI wake, and shutdown.

The per-queue `atl1c_qregs` array is a key integration point between software queue indices and hardware register layout.

## Risks

DMA/ring logic is the highest risk area. Descriptor ownership, next-to-use/clean indices, DMA unmapping, and skb lifetime must remain consistent across normal TX/RX, errors, close, reset, and NAPI budget completion. The driver intentionally limits DMA to 32 bits due to hardware high-address constraints.

`atl1c_init_ring_ptrs()` loops over `j` but uses `buffer_info[i]` in the TX initialization inner loop, which appears suspicious because it does not advance by `j`. Any change around buffer state initialization should inspect this carefully.

RX supports only one RFD per packet; multi-RFD packets log a warning/TODO. Jumbo or fragmented RX behavior depends on hardware never returning unsupported multi-RFD packets in normal configurations.

Interrupt masking is shared between hard IRQ and NAPI completion via `intr_mask_lock`. Incorrect unmask ordering can lose interrupts or leave queues disabled.

Suspend/resume, link-change, and reset work all interact with `__AT_DOWN`, `__AT_RESETTING`, IRQ disable, NAPI disable, and hardware reset. Race regressions can cause deadlocks, use-after-free of rings, or IRQs firing after teardown.

## Test/Build Signals

Build signals include successful linkage of `atl1c_main.o` with `atl1c_hw.o` and `atl1c_ethtool.o`, plus current netdev/NAPI/PM API compatibility.

Runtime validation should cover PCI probe/remove, interface up/down, TX/RX under load, BQL queue accounting, MSI and shared IRQ fallback, VLAN RX/TX, TSO/TSO6/checksum offloads, MTU changes per NIC type, multicast/promiscuous modes, link flaps, ethtool link changes, suspend/resume with and without WOL, shutdown wake configuration, and PCI error recovery.
