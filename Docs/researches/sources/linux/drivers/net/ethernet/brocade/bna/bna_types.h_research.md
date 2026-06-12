# Research: sources/linux/drivers/net/ethernet/brocade/bna/bna_types.h

## Purpose
`bna_types.h` defines the primary BNA control-plane and data-path types used by the Brocade/QLogic CNA Ethernet driver. It is the shared contract between the hardware-abstraction layer (`bna_*`) and the Linux-facing adapter driver (`bnad_*`).

## Important APIs/Data Structures
- Status/resource enums define common control values: `enum bna_status`, `enum bna_cleanup_type`, `enum bna_cb_status`, `enum bna_res_type`, `enum bna_mem_type`, and `enum bna_intr_type`.
- Resource index enums define positional contracts for memory/interrupt resource arrays: `enum bna_res_req_type`, `enum bna_mod_res_req_type`, `enum bna_tx_res_req_type`, and `enum bna_rx_mem_type`.
- Device and module structures include `struct bna`, `struct bna_ioceth`, `struct bna_enet`, `struct bna_ethport`, `struct bna_stats_mod`, `struct bna_tx_mod`, `struct bna_rx_mod`, `struct bna_ucam_mod`, and `struct bna_mcam_mod`.
- TX structures include `struct bna_tcb`, `struct bna_txq`, `struct bna_tx`, `struct bna_tx_config`, and `struct bna_tx_event_cbfn`.
- RX structures include `struct bna_rcb`, `struct bna_rxq`, `union bna_rxq_u`, `struct bna_ccb`, `struct bna_cq`, `struct bna_rss_config`, `struct bna_hds_config`, `struct bna_rx_config`, `struct bna_rxp`, `struct bna_rxf`, `struct bna_rx`, and `struct bna_rx_event_cbfn`.
- Queue/page-table structures include `struct bna_mem_descr`, `struct bna_mem_info`, `struct bna_intr_info`, `struct bna_res_info`, and `struct bna_qpt`.

## Control Flow
- This header has no executable control flow, but it encodes state-machine events and flags consumed by implementation files. RX state uses `enum bna_rx_event`; RX filter uses `enum bna_rxf_event`; TX events are declared elsewhere but `struct bna_tx` stores the FSM callback.
- Lifecycle control is represented through flags: TX/RX ENET started/enabled bits, module loopback bits, ENET pause/MTU change bits, ethport admin/rx bits, RSS pending bits, and BNA module init bits.
- Resource allocation flows depend on callers filling `struct bna_res_info` arrays using the enum indices before `bnad` allocates memory and calls BNA creation functions.

## Dependencies
- Includes `cna.h`, `bna_hw_defs.h`, `bfa_cee.h`, and `bfa_msgq.h`.
- Embeds BFA and BFI types, including IOC, CEE, flash, message queue, ENET command payloads, ENET stats, and DMA address representations.
- Uses Linux list and network constants indirectly through included headers.

## Integration Points
- `bna_tx_rx.c` consumes most TX/RX/RXF structures and state enums to build queues and firmware messages.
- `bnad.h` stores `struct bna` inside `struct bnad`, exposes BNA callbacks to the Linux driver, and stores pointers to `struct bna_tcb`, `struct bna_rcb`, and `struct bna_ccb`.
- `bnad_ethtool.c` reads BNA stats, rid masks, queue counters, and ENET pause state through these structures.
- Firmware/debug paths access `struct bna_ioceth`, `struct bfa_flash`, and `struct bfa_cee` members through `struct bna`.

## Risks
- Resource enum ordering is an ABI-like internal contract. Reordering or adding entries without updating request/allocation users will allocate the wrong memory for queue contexts.
- Several structures are shared between interrupt/NAPI/cleanup contexts; flag semantics and volatile producer/consumer pointers must remain consistent.
- Comments note that some list node members "should be the first one"; code uses list traversal and casts in places that rely on this layout.
- `struct bna_rxf` contains many pending/active queues and bitmasks; changes to field meanings can break RX mode, VLAN, multicast, and RSS replay.
- Hardware stats are read as packed `u64` arrays in ethtool code, so layout changes can alter exported statistic ordering.

## Test/Build Signals
- Build should catch missing BFI/BFA types and prototype mismatches, but not semantic resource-index drift.
- Useful runtime checks include creating/destroying TX/RX objects, changing ring sizes, enabling RSS paths, toggling VLAN strip/filtering, and reading ethtool stats.
- Any changes to stats structures require verifying `ethtool -S` count, string order, and data order together.
