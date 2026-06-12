# Research: sources/linux/drivers/net/ethernet/realtek/rtase/rtase.h

## Purpose

`rtase.h` is the private hardware and state definition header for the Realtek Automotive Switch Ethernet PCIe driver. It defines chip-version masks, queue/ring sizes, descriptor formats, register offsets, bit fields, interrupt moderation limits, VLAN and multicast filter constants, QoS parameters, statistics structures, interrupt-vector/ring state, and the main `rtase_private` device state used by the implementation.

## Important APIs/Data Structures

- Hardware-version constants include `RTASE_HW_VER_MASK` and specific versions such as `RTASE_HW_VER_906X_7XA`, `RTASE_HW_VER_906X_7XC`, `RTASE_HW_VER_907XD_V1`, and `RTASE_HW_VER_907XD_VA`.
- Queue and sizing constants define `RTASE_NUM_TX_QUEUE`, `RTASE_NUM_RX_QUEUE`, function queue counts, descriptor count (`RTASE_NUM_DESC`), ring byte sizes, TX stop/start thresholds, RX buffer size, and maximum jumbo size.
- `enum rtase_registers` enumerates MAC, DMA descriptor, interrupt, RX/TX config, EPHY, VLAN, FIFO, moderation, queue, and miscellaneous register offsets with related bit masks.
- `enum rtase_desc_status_bit` defines shared descriptor ownership and ring-end bits.
- `enum rtase_sw_flag_content` records whether MSI or MSI-X is enabled in software state.
- `struct rtase_tx_desc` is the packed TX descriptor containing option words, DMA address, and reserved fields. Associated macros describe first/last fragment, GSO, VLAN, and checksum command bits.
- `union rtase_rx_desc` represents RX descriptors in command and status views. Associated macros describe first/last fragment, error bits, protocol/checksum status, VLAN tag availability, and packet-size masks.
- `struct rtase_int_vector` models one interrupt/NAPI vector with IRQ number, name, register addresses, interrupt mask, ring list, NAPI object, and poll callback.
- `struct rtase_ring` holds descriptor memory, DMA address, producer/consumer indexes, queue index/type, skb and data-buffer arrays, per-descriptor length or DMA address metadata, list linkage, handler callback, and allocation-failure counter.
- `struct rtase_txqos` stores credit and slope values for TX quality-of-service shaping.
- `struct rtase_stats` stores driver-maintained TX/RX drops, multicast, and RX error counters.
- `struct rtase_private` is the main device state: MMIO base, software flags, PCI/netdev pointers, RX buffer size, page pool, TX/RX rings, TX QoS, tally counter DMA state, VLAN filter state, MSI-X entries, interrupt vectors, stats, queue counts, interrupt moderation values, and hardware version.

## Control Flow

The header has no executable control flow, but it defines the state machine pieces used by the implementation. A typical driver path would identify hardware with the version constants, allocate and initialize `rtase_private`, configure queue counts and interrupt moderation limits, allocate TX/RX rings using `RTASE_NUM_DESC` and ring-size macros, program descriptor base registers from `enum rtase_registers`, enable RX/TX through `RTASE_CHIP_CMD`, process interrupts through `rtase_int_vector`, and walk `rtase_ring` descriptors using ownership/ring-end bits.

Descriptor control is implied by the definitions. TX code prepares `struct rtase_tx_desc` option bits for segmentation, checksum, VLAN, and DMA address before setting ownership. RX code programs the command view with buffers, then later reads the status view for packet length, checksum status, VLAN tag, and error flags. Ring indexes in `struct rtase_ring` track current and dirty descriptors for completion and refill.

## Dependencies

- Linux kernel networking and PCI types are assumed by the declarations: `struct pci_dev`, `struct net_device`, `struct sk_buff`, `struct napi_struct`, `struct page_pool`, `struct msix_entry`, `struct list_head`, `dma_addr_t`, fixed-width integer types, and endian-qualified types.
- Kernel macros such as `BIT()`, `GENMASK()`, `PAGE_SIZE`, `SKB_DATA_ALIGN()`, `VLAN_ETH_HLEN`, `ETH_FCS_LEN`, `MAX_SKB_FRAGS`, and `IFNAMSIZ` are required.
- The implementation must include appropriate kernel headers before or alongside this private header so these types and macros are available.
- Hardware behavior depends on the Realtek Automotive Switch PCIe register and descriptor ABI encoded in this file.

## Integration Points

- `rtase_main.c` is the expected primary consumer, as indicated by the Makefile building `rtase_main.o`.
- The register enum and descriptor macros are the contract between the C driver and the NIC's MMIO/DMA interface.
- `rtase_private` integrates PCI resources, netdev state, interrupt vectors, NAPI, page-pool-backed RX buffers, DMA descriptor rings, VLAN filters, queue/QoS configuration, and statistics.
- MSI/MSI-X state is represented both by software flags and `msix_entry`/`rtase_int_vector` arrays, tying interrupt allocation to NAPI polling and ring ownership.
- VLAN filtering and multicast filtering constants provide integration points for netdev feature operations and receive-mode programming.

## Risks

- Packed descriptor layouts must match hardware exactly. Any field reordering, type change, or alignment change would corrupt DMA communication.
- Ring sizes and thresholds are shared assumptions across allocation, queue stopping, descriptor indexing, and hardware programming.
- `RTASE_RX_BUF_SIZE` is derived from page size and skb shared-info alignment; jumbo limits and DMA buffer management depend on that expression remaining consistent with RX allocation.
- The RX descriptor union has command and status interpretations over the same memory. Implementation code must use the correct view for ownership handoff versus completion processing.
- Interrupt moderation masks and maximums are defined here but must be encoded correctly by implementation code; invalid values can increase latency, cause interrupt storms, or drop completions.
- Queue constants expose more hardware queues than function queue defaults. Code must avoid programming or polling queues that were not allocated/enabled.
- The header assumes a broad set of kernel types without including headers itself; include-order mistakes in implementation files can cause build failures.

## Test/Build Signals

- A successful `CONFIG_RTASE` build verifies that all types/macros referenced by `rtase.h` are available to the implementation.
- Descriptor layout checks are not present in this file; useful validation would include compile-time size/alignment assertions in the implementation.
- Runtime signals should include successful hardware-version detection, descriptor-ring allocation at the defined sizes, interrupt-vector setup, NAPI polling, RX/TX packet flow, VLAN tag handling, checksum offload behavior, and jumbo MTU limits based on `RTASE_MAX_JUMBO_SIZE`.
- Stress tests should exercise all enabled TX/RX queues, descriptor wrap at `RTASE_NUM_DESC`, RX allocation failure accounting, TX stop/start thresholds, MSI/MSI-X fallback, interrupt moderation settings, VLAN filter table limits, and multicast filter programming.
