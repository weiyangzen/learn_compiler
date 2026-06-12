# Research: sources/linux/include/linux/qed/qed_ll2_if.h

## Purpose
`qed_ll2_if.h` defines the public Light L2 interface for protocol drivers that need a lower-level packet path outside the main Ethernet netdev queues. It supports FCoE, TCP ULP, out-of-order, RoCE, iWARP, test, and related control traffic.

## Important APIs/Data Structures
- Connection classification: `enum qed_ll2_conn_type`, `enum qed_ll2_rx_conn_type`, `enum qed_ll2_roce_flavor_type`, `enum qed_ll2_tx_dest`, and `enum qed_ll2_error_handle`.
- Packet and stats data: `struct qed_ll2_stats`, `struct qed_ll2_comp_rx_data`, and `struct qed_ll2_tx_pkt_info`.
- Callback types: RX completion/release, TX completion/release, and slowpath callbacks, collected in `struct qed_ll2_cbs`.
- Connection acquisition: `struct qed_ll2_acquire_data_inputs` and `struct qed_ll2_acquire_data`.
- Public simplified ops: `struct qed_ll2_cb_ops`, `struct qed_ll2_params`, `enum qed_ll2_xmit_flags`, and `struct qed_ll2_ops`.

## Control Flow
Two layers are visible. The simplified public LL2 flow registers SKB callbacks, starts LL2 with MTU/MAC/VLAN settings, transmits SKBs, reads stats, and stops. The lower connection-oriented flow acquires an LL2 connection with callbacks and descriptors, posts RX buffers, prepares TX packets/fragments through RDMA ops, completes/releases packets via callbacks, and finally terminates/releases the connection.

## Dependencies
It includes Linux types, interrupt, netdevice, PCI, skbuff, kernel, slab headers, and `qed_if.h`. The exported allocation stubs depend on `CONFIG_QED_LL2`.

## Integration Points
- Referenced by FCoE, iSCSI, NVMe/TCP, and RDMA public ops as their LL2 access path.
- RDMA exposes more detailed LL2 connection operations in `qed_rdma_if.h`.
- Common QED lifecycle and device handles come from `qed_if.h`.

## Risks
- Callback ownership is subtle: completion versus release callbacks have different lifetime meanings for buffers and cookies.
- `QED_LL2_UNUSED_HANDLE` and connection handles must be checked to avoid using stale or uninitialized paths.
- Build-time stubs can leave ops NULL when `CONFIG_QED_LL2` is disabled; callers must not assume availability.
- Packet destination, checksum flags, VLAN handling, and fragment counts must match firmware expectations.

## Test/Build Signals
- Build both `CONFIG_QED_LL2` enabled and disabled paths.
- Runtime tests should cover register-before-start, RX buffer posting/completion/release, TX packet/fragments, FIP discovery flag handling, stats, stop, and error policies for too-big/no-buffer packets.
