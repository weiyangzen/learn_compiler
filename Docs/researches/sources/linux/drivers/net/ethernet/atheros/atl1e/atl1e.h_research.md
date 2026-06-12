# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e.h

## Purpose

`atl1e.h` is the central private header for the `atl1e` Ethernet driver. It defines driver-wide constants, descriptor formats, RX/TX ring state, hardware and adapter structs, WOL flags, advertised-link constants, DMA mapping metadata, MMIO access macros, and cross-file function declarations.

It is the shared contract among the `atl1e` driver sources. In this work item it is used by `atl1e_hw.c` and `atl1e_ethtool.c`; the Makefile also shows it is used by build-linked files outside the listed subset.

## Important APIs/Data Structures

Important constants include PCI command/BAR constants, Wake-on-LAN flags, speed/duplex sentinels, driver error codes (`AT_ERR_*`), jumbo limits, VLAN tag conversion macros, queue/page limits, DMA masks, watchdog/timeouts, EEPROM/register lengths, and advertisement masks.

Important descriptor and ring structures are:

- `struct atl1e_tpd_desc`: TX descriptor with DMA address and two control words.
- `struct atl1e_recv_ret_status`: receive return status with sequence/hash fields, packet length/checksum word, packet flags, error flags, and VLAN tag.
- `struct atl1e_tx_buffer`: per-TX-descriptor skb, DMA address, length, and map type.
- `struct atl1e_rx_page` and `struct atl1e_rx_page_desc`: page-based RX buffer state with DMA address, virtual address, write-offset metadata, read offset, active page, and sequence tracking.
- `struct atl1e_tx_ring` and `struct atl1e_rx_ring`: TX descriptor ring and RX page/ring state.
- `struct atl1e_hw`: hardware identity, MMIO range, MAC addresses, link/advertisement state, interrupt timers, RSS/RRS settings, DMA block sizes, and PHY flags.
- `struct atl1e_adapter`: netdev/pci private state, NAPI, MII info, hw/stats, WOL/link state, locks, work/timers, coherent ring memory, TX/RX rings, flags, PCI state, and config-space backup pointer.

It declares cross-file functions: `atl1e_check_options()`, `atl1e_up()`, `atl1e_down()`, `atl1e_reinit_locked()`, `atl1e_reset_hw()`, and `atl1e_set_ethtool_ops()`, plus `atl1e_driver_name`.

## Control Flow

The header itself has no executable flow. It defines the structures used by the runtime flow:

- TX flow fills `atl1e_tpd_desc` word2/word3 fields for buffer length, VLAN tag, EOP, checksum, segmentation, header length, and MSS, while `atl1e_tx_buffer` tracks the skb and DMA mapping.
- RX flow uses page descriptors instead of one-skb-per-RFD descriptors: hardware writes into RX pages and updates write-offset metadata; software consumes offsets and parses `atl1e_recv_ret_status`.
- Hardware flow stores autonegotiation, MII advertisement, timers, and DMA block settings in `struct atl1e_hw`.
- Lifecycle flow uses `struct atl1e_adapter` to coordinate netdev, PCI, workqueues, timers, rings, and flags.

## Dependencies

The file includes Linux interrupt, PCI, netdevice, etherdevice, SKB, slab/list/delay/sched, IP/IPv6/TCP/UDP, MII, I/O, vmalloc/page, ethtool, VLAN, workqueue, and checksum headers. It includes `atl1e_hw.h`, which supplies register constants and hardware helper declarations used by implementation files.

The MMIO macros depend on `hw_addr` being a valid mapped BAR pointer. The structures depend on Linux types such as `dma_addr_t`, `resource_size_t`, `atomic_t`, `rwlock_t`, `spinlock_t`, `napi_struct`, `timer_list`, and `work_struct`.

## Integration Points

`atl1e_hw.c` consumes `struct atl1e_hw`, MAC address fields, advertisement fields, NIC type, MMIO macros, and error codes. `atl1e_ethtool.c` consumes adapter/hw state, WOL flags, EEPROM constants, and lifecycle helpers.

The build-linked but out-of-scope `atl1e_main.c` is expected to own netdev registration, ring allocation, packet path, and implementations of `atl1e_up()`, `atl1e_down()`, and `atl1e_reinit_locked()`. `atl1e_param.c` is expected to implement `atl1e_check_options()`.

## Risks

Descriptor bitfields are hardware contracts. Mistakes in masks or shifts can break TX segmentation/checksum offloads, VLAN insertion, RX status interpretation, or packet length handling.

There is a typo-like macro risk: `AT_TPD_TAG_TO_VLAN_TAG` references `_tdp` instead of `_tpd`, which would fail or miscompile if used. This should be treated carefully before relying on that macro.

The RX design uses page buffers and write-offset metadata, so lifetime and synchronization bugs can affect multiple packets per page. The details are likely in `atl1e_main.c`, outside this work item.

The header declares functions implemented across multiple objects, so prototype drift can break the aggregate build. It also exposes direct MMIO macros without read-modify-write safety; callers must handle locking and ordering.

## Test/Build Signals

Build signals include successful compilation of all `atl1e` objects with this header and no prototype mismatches. Runtime signals include successful probe, valid MAC address handling, link negotiation, ethtool operations, TX/RX with checksum/TSO/VLAN features, RX page recycling, suspend/resume, and WOL.

Because part of the driver is out of this work item, full validation requires the linked `atl1e_main.o` and `atl1e_param.o` paths as well as the researched hardware and ethtool files.
