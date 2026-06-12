# Research: sources/linux/include/linux/qed/eth_common.h

## Purpose
`eth_common.h` defines the Ethernet-specific host/firmware interface for QED. It describes Ethernet TX/RX buffer descriptors, completion queue entries, TPA aggregation CQEs, tunnel parsing metadata, RSS hash identifiers, queue zones, and Ethernet doorbell data.

## Important APIs/Data Structures
- Version and limits: `ETH_HSI_VER_MAJOR`, `ETH_HSI_VER_MINOR`, descriptor page sizes, RX/TX BD limits, RSS table/key sizes, TPA limits, filter counts, and maximum LSO payload/header values.
- TX descriptors: `struct eth_tx_1st_bd`, `struct eth_tx_2nd_bd`, `struct eth_tx_3rd_bd`, `struct eth_tx_4th_bd`, `struct eth_tx_bd`, `union eth_tx_bd_types`, and associated bitfield structures such as `eth_tx_1st_bd_flags`.
- RX descriptors/CQEs: `struct eth_rx_bd`, `struct eth_fast_path_rx_reg_cqe`, TPA start/continue/end CQEs, `struct eth_slow_path_rx_cqe`, `union eth_rx_cqe`, and `enum eth_rx_cqe_type`.
- Parsing and offload enums: `enum eth_rx_tunn_type`, `enum eth_tx_tunn_type`, `enum eth_l4_pseudo_checksum_mode`, `enum rss_hash_type`, and `enum dst_port_mode`.
- Queue/doorbell state: `struct mstorm_eth_queue_zone`, `struct xstorm_eth_queue_zone`, and `struct eth_db_data`.

## Control Flow
The header models the datapath sequence. For transmit, software fills one or more TX BDs, sets checksum/LSO/tunnel flags, and rings an Ethernet doorbell. For receive, hardware writes RX CQEs that software interprets by CQE type, including regular packets, slow-path completions, and TPA aggregation segments.

## Dependencies
The header relies on types and constants provided transitively by the QED common headers in consumers. It uses fixed-width Linux integer types and shared firmware constants such as vport and traffic-class limits.

## Integration Points
- Included directly by `qed_eth_if.h`, which exposes the public Ethernet ops table to clients.
- Completion types feed `qed_eth_ops.eth_cqe_completion`.
- Descriptor and doorbell structures are used with `qed_chain` rings and status blocks managed through `qed_if.h`.
- RSS constants align with `qed_update_vport_rss_params` in the public Ethernet interface.

## Risks
- Descriptor sizes and reserved fields are firmware ABI; changing them can break NIC datapath.
- LSO and tunnel offset limits are tight and must match packet parser expectations.
- CQE type dispatch must handle TPA and slow-path entries distinctly; treating the union as the wrong variant corrupts packet processing.
- Ring accounting depends on page size and next-page BD rules defined here.

## Test/Build Signals
- Build success for Ethernet QED consumers is the first signal.
- Datapath tests should cover non-LSO, LSO, tunneled LSO, checksum offload, RSS classification, TPA/GRO-style aggregation, and slow-path CQEs.
- Runtime stats and packet traces should confirm RX/TX completion interpretation and doorbell progress.
