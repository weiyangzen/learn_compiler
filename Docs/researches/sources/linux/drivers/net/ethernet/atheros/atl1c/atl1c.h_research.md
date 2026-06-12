# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/atl1c.h

## Purpose

`atl1c.h` is the central private header for the `atl1c` Ethernet driver. It ties Linux networking headers to the driver-specific hardware register header, defines descriptor formats, ring and adapter state, packet offload bit layouts, Wake-on-LAN flags, queue limits, MTU limits, DMA mapping metadata, and MMIO access macros.

The file provides the common type vocabulary used by `atl1c_main.c`, `atl1c_hw.c`, and `atl1c_ethtool.c`. It is not a public UAPI header; it models the private contract between the driver core, hardware helper layer, ethtool layer, and Linux kernel networking subsystems.

## Important APIs/Data Structures

The most important data structures are:

- `struct atl1c_tpd_desc` and `struct atl1c_tpd_ext_desc`: transmit packet descriptors. They carry buffer length, VLAN tag, offload control word, packet length for extended TSO cases, and DMA address.
- `struct atl1c_recv_ret_status`: receive return descriptor with checksum, RFD count/index, RSS hash, VLAN tag, flags, packet size, error bits, protocol bits, and updated ownership bit.
- `struct atl1c_rx_free_desc`: receive free descriptor containing a DMA buffer address.
- `struct atl1c_hw`: hardware configuration and runtime state, including MMIO base, device IDs, NIC type, DMA ordering, link capabilities, MAC address, advertised modes, interrupt mask, timers, queue burst sizes, ASPM flags, and PHY state.
- `struct atl1c_ring_header`: one coherent DMA allocation shared by descriptor rings.
- `struct atl1c_buffer`: per-descriptor software tracking for `skb`, DMA handle, length, map type, direction, and free/busy state.
- `struct atl1c_tpd_ring`, `struct atl1c_rfd_ring`, and `struct atl1c_rrd_ring`: software ring metadata, indices, descriptors, buffer_info arrays, and NAPI contexts.
- `struct atl1c_adapter`: netdev/pci private state holding `net_device`, `pci_dev`, `atl1c_hw`, stats, MII info, queue counts, work/timer objects, WOL state, rings, link state, and synchronization primitives.

Important macros include descriptor accessors (`ATL1C_TPD_DESC`, `ATL1C_RFD_DESC`, `ATL1C_RRD_DESC`), field encodings for TPD/RRS words, VLAN byte-swap helpers, buffer state/map helpers, and MMIO accessors (`AT_READ_REG`, `AT_WRITE_REG`, `AT_READ_REGW`, array variants).

The file declares cross-file functions: `atl1c_reinit_locked()`, `atl1c_reset_hw()`, and `atl1c_set_ethtool_ops()`, plus `atl1c_driver_name`.

## Control Flow

The header itself has no executable control flow, but it encodes the runtime flow used by the driver:

- TX flow allocates one or more `atl1c_tpd_desc` entries, fills offload/VLAN/DMA fields, marks the final descriptor with `TPD_EOP`, stores the `skb` in the final `atl1c_buffer`, and advances the producer index.
- RX flow preposts `atl1c_rx_free_desc` DMA buffers, hardware writes `atl1c_recv_ret_status`, NAPI checks `RRS_RXD_UPDATED`, validates error bits, unmaps the buffer, creates an `skb`, handles VLAN/checksum metadata, clears RRD ownership, and replenishes RFD entries.
- Interrupt flow relies on `struct atl1c_hw::intr_mask`, `intr_mask_lock`, and NAPI objects embedded in TX/RX rings.
- Device lifecycle flow uses `struct atl1c_adapter` as the shared state passed among probe, open, close, reset, suspend/resume, and ethtool callbacks.

## Dependencies

This header includes many kernel interfaces: interrupt handling, PCI, netdevice, etherdevice, SKB, DMA-relevant types, IP/IPv6/TCP/UDP headers, MII, ethtool, VLAN, workqueues, checksum helpers, and `atl1c_hw.h`.

It depends on Linux endian types (`__le16`, `__le32`, `__le64`), NAPI, `atomic_t`, `spinlock_t`, `timer_list`, and `work_struct`. It also depends on register constants and field helpers from `atl1c_hw.h`.

## Integration Points

The file integrates:

- Linux netdev APIs with driver state through `struct atl1c_adapter`.
- PCI/MMIO register access with `struct atl1c_hw::hw_addr` through `AT_*` macros.
- Hardware descriptor formats with Linux SKB and DMA mapping state through ring and buffer structs.
- MII/ethtool operations through `mii_if_info`, advertised mode fields, WOL flags, and declarations consumed by ethtool code.
- Multi-queue support through arrays sized by `AT_MAX_TRANSMIT_QUEUE` and `AT_MAX_RECEIVE_QUEUE`.

`atl1c_main.c` owns most lifecycle and datapath use of these structures; `atl1c_hw.c` consumes `struct atl1c_hw`; `atl1c_ethtool.c` consumes adapter/hw state for user queries and configuration.

## Risks

Descriptor bit definitions are high risk. Any mismatch between `TPD_*`, `RRS_*`, and hardware interpretation can corrupt TX offloads, drop RX packets, mis-handle VLAN tags, or complete descriptors incorrectly.

The DMA model uses one 32-bit constrained hardware scheme with shared high-address registers in implementation. Ring and buffer metadata must stay consistent with descriptor counts, DMA directions, and ownership state or the driver can leak mappings, double-unmap, or reuse buffers still owned by hardware.

The `AT_READ_REG`/`AT_READ_REGW` hibernate path performs double reads when `hw->hibernate` is true. Any caller assumptions about side effects on read-clear registers must account for this macro behavior.

There is a visible declaration of `atl1c_reset_hw()` in the header, while the researched implementation file provides reset functionality as a static `atl1c_reset_mac()` rather than an exported `atl1c_reset_hw()` body. Build success depends on whether no linked code references the declared external symbol.

## Test/Build Signals

Build signals include successful compilation of all `atl1c` objects with this header, especially type consistency between descriptors, rings, and helper prototypes. Warnings around endian conversions, pointer casts, or missing prototypes are meaningful.

Runtime signals include correct queue bring-up, no DMA mapping warnings, NAPI polling without stalls, working checksum/VLAN/TSO behavior, accurate MTU bounds by NIC type, stable ethtool link settings, and no suspend/resume or WOL regressions. Descriptor-heavy changes should be validated under traffic with VLAN, TSO, IPv6, jumbo MTU where supported, and link flap scenarios.
