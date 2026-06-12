# Research: sources/linux/drivers/net/ethernet/engleder/tsnep.h

## Purpose
- This is the central internal header for the Engleder TSN endpoint Ethernet driver.
- It defines ring sizing, adapter/queue/TX/RX state structures, gate-control and RX classification structures, XDP/AF_XDP state, and cross-file function prototypes.

## Important APIs/Data Structures
- Driver identity and ring constants include `TSNEP`, `TSNEP_RING_SIZE`, `TSNEP_RING_MASK`, `TSNEP_RING_RX_REFILL`, `TSNEP_RING_RX_REUSE`, `TSNEP_RING_ENTRIES_PER_PAGE`, and `TSNEP_RING_PAGE_COUNT`.
- `struct tsnep_gcl` stores gate-control-list MMIO address, base/cycle timing, operations, change state, and start/change limits.
- RX classification structures are `enum tsnep_rxnfc_filter_type`, `struct tsnep_rxnfc_filter`, and `struct tsnep_rxnfc_rule`.
- Descriptor software state is represented by `struct tsnep_tx_entry`, `struct tsnep_tx`, `struct tsnep_rx_entry`, and `struct tsnep_rx`.
- `struct tsnep_queue` binds optional TX/RX rings, NAPI, IRQ number, interrupt mask, and coalescing register state.
- `struct tsnep_adapter` is the top-level device state: netdev, PHY/MDIO, platform device, MMIO, gate control, PTP, RXNFC, XDP, TX/RX rings, and combined queues.
- Declares `extern const struct ethtool_ops tsnep_ethtool_ops` and prototypes for PTP, TC, RXNFC, XDP, timestamping, IRQ coalescing, and AF_XDP pool setup.

## Control Flow
- Main driver code allocates and initializes `struct tsnep_adapter`, then populates TX/RX ring arrays and combined queue descriptors according to hardware queue count.
- TX and RX paths operate over fixed-size 256-entry rings with per-entry descriptor pointers, DMA addresses, software ownership flags, packet buffers, and counters.
- Optional features route through the declared helpers: ethtool uses `tsnep_ethtool_ops`, timestamp configuration uses PTP helpers, traffic control uses TC setup, RX classification uses RXNFC helpers, and XDP/AF_XDP uses XDP pool/program helpers.
- When `CONFIG_TSNEP_SELFTESTS` is disabled, inline stubs return no support or do nothing, allowing ethtool code to call the self-test hooks unconditionally.

## Dependencies
- Includes `tsnep_hw.h` for register offsets, descriptor layout, GCL operation layout, queue count, descriptor size, and hardware constants.
- Includes Linux platform, DMA, etherdevice, PHY, ethtool, timestamping, PTP clock, miscdevice, and XDP headers.
- Assumes sibling implementation files provide PTP, TC, RXNFC, XDP, ethtool, main datapath, coalescing, and AF_XDP helpers.

## Integration Points
- Shared by the TSNEP implementation objects listed in the Makefile, making it the common contract among main, ethtool, PTP, TC, RXNFC, XDP, and optional self-test code.
- Exposes ethtool operations for installation on the netdev.
- Bridges hardware definitions from `tsnep_hw.h` into software state used by ethtool stats, coalescing, timestamping, gate control, and queue management.

## Risks
- Ring sizes and page-count macros assume descriptor size and page size relationships; changes to `TSNEP_DESC_SIZE` or architecture page size can affect ring page allocation.
- `TSNEP_RING_SIZE` is a power of two and many consumers likely depend on `TSNEP_RING_MASK`; changing it requires careful audit.
- `struct tsnep_adapter` has multiple concurrency domains: gate-control mutex, PTP spinlock, RXNFC mutex, NAPI/IRQ state, and XDP program lifetime.
- Self-test stubs return `-EOPNOTSUPP`; ethtool count/string handling must tolerate that value.
- TX/RX entries use unions for SKB, XDP frame, AF_XDP zero-copy, page, and XDP buffers, so type fields and pool state must remain consistent to avoid freeing buffers through the wrong path.

## Test/Build Signals
- Build signals include successful compilation of every TSNEP object against this header and no unresolved references for declared helpers.
- Configuration signals include correct behavior with and without `CONFIG_TSNEP_SELFTESTS`.
- Runtime signals include stable ring initialization, NAPI queue operation, ethtool ops availability, PTP timestamp configuration, RXNFC rule management, XDP program/pool setup, and IRQ coalescing get/set operations.
