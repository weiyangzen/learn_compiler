# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe.h

## Purpose
This is the primary ixgbe driver header. It defines driver-wide constants, ring and adapter structures, feature flags, queue and buffer helpers, PTP/XDP/FDir/SR-IOV declarations, board-family externs, and function prototypes shared across ixgbe source files.

## Important APIs/Data Structures
- Descriptor and buffer sizing macros define TX/RX descriptor defaults, maximums for hardware families, RX buffer sizes, SKB padding, and DMA attributes.
- `enum ixgbe_tx_flags` describes per-TX-buffer offload flags such as VLAN, TSO, timestamp, checksum, IPsec, software VLAN, and FCoE.
- `struct ixgbe_tx_buffer` and `struct ixgbe_rx_buffer` store per-descriptor software state for SKB, XDP frame, DMA, page, and XDP buffer ownership.
- `struct ixgbe_ring` is the central queue object, carrying descriptor memory, queue indices, state bits, stats, XDP/XSK fields, NAPI vector backpointer, and RX buffer sizing.
- `struct ixgbe_q_vector`, `struct ixgbe_ring_container`, and `ixgbe_for_each_ring()` define interrupt/NAPI grouping.
- `struct ixgbe_adapter` is the device instance state, including netdev, PCI device, devlink handles, flags, queues, q_vectors, DCB, hardware struct, stats, link state, service work, Flow Director state, firmware flags, PTP state, SR-IOV state, RSS tables, and optional feature state.
- Inline helpers include `ixgbe_from_netdev()`, XDP ring selection helpers, `ixgbe_max_rss_indices()`, `txring_txq()`, `ixgbe_ptp_rx_hwtstamp()`, and `ixgbe_enabled_xdp_adapter()`.

## Control Flow
The header itself mostly supplies declarations, but several inline helpers contain fast-path decisions. RX timestamp handling checks descriptor status bits and chooses packet-buffer or register timestamp extraction, updating `last_rx_timestamp` when a register timestamp is consumed. XDP ring selection uses `ixgbe_xdp_locking_key` to decide whether CPU id is modulo-limited. RX buffer sizing chooses 3K, build_skb, or 2K buffers based on ring state and page size.

## Dependencies
The header includes kernel networking, PCI, PHY, PTP, timecounter, devlink, VLAN, XDP, and optional feature headers. It depends heavily on `ixgbe_type.h`, `ixgbe_common.h`, `ixgbe_dcb.h`, `ixgbe_e610.h`, optional `ixgbe_fcoe.h`, and `ixgbe_ipsec.h`.

## Integration Points
Every listed ixgbe C file includes this header directly or indirectly. Hardware-family files publish `ixgbe_info` instances declared here. Devlink code uses `struct ixgbe_adapter` devlink fields. Flow Director functions from `ixgbe_82599.c` are prototyped here for ethtool and main driver use. PTP, XDP, SR-IOV, debugfs, hwmon, FCoE, and IPsec modules all integrate through fields and prototypes in this header.

## Risks
Because this header defines large shared structures, field layout and cacheline placement affect many fast paths. Conditional feature declarations must stay aligned with Makefile object inclusion and preprocessor guards. Inline helpers can hide side effects, such as `ixgbe_ptp_rx_hwtstamp()` updating timestamp watchdog state. The duplicated `saved_rst_vfstats` field in `struct vf_data_storage` is visible in this source and would be a compile-time struct redefinition issue unless reconciled elsewhere in the actual build context.

## Test/Build Signals
The strongest signal is building ixgbe across feature matrices: base, DCB, FCoE, HWMON, DEBUG_FS, IPsec, PCI_IOV, and XDP/XSK. Runtime coverage should include queue allocation, interrupt/NAPI operation, XDP and AF_XDP, PTP RX timestamp paths, SR-IOV VF state, Flow Director programming, devlink registration, and RSS table handling.
