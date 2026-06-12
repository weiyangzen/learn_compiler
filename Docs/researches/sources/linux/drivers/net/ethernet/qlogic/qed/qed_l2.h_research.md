# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_l2.h

## Purpose
`qed_l2.h` defines the internal QED Ethernet/L2 slowpath interface. It provides data structures and prototypes for RSS, TPA/GRO, vport start/update/stop, accept mode, unicast/multicast filters, aRFS/GFT filters, statistics, queue-CID management, RX/TX queue ramrods, multicast hashing, and queue coalescing.

## Important APIs/Data Structures
- `struct qed_rss_params` carries RSS enable/update flags, engine ID, capability bits, table size, indirection table of RX queue handles, and RSS key.
- `struct qed_sge_tpa_params` carries TPA/GRO enablement and aggregation sizing fields used during vport updates.
- `enum qed_filter_opcode`, `enum qed_filter_ucast_type`, `struct qed_filter_ucast`, and `struct qed_filter_mcast` describe firmware filter operations for MAC, VLAN, MAC/VLAN, inner/tunnel variants, VNI, and multicast bin programming.
- `enum qed_tpa_mode`, `struct qed_sp_vport_start_params`, and `struct qed_sp_vport_update_params` describe vport lifecycle and update configuration.
- `struct qed_filter_accept_flags` and `QED_ACCEPT_*` bits define RX/TX accept-mode programming for matched/unmatched unicast, multicast, broadcast, and any-VNI traffic.
- `struct qed_arfs_config_params` describes GFT/aRFS searcher mode and protocol families.
- `struct qed_queue_cid_params`, `struct qed_queue_cid_vf_params`, and `struct qed_queue_cid` define the opaque queue handle used by queue start/stop/coalescing paths.
- Function prototypes expose L2 allocation/setup/free, queue-CID conversion/release, vport operations, RX/TX queue ramrods/stops/updates, filters, stats, aRFS filters, multicast hashing, and coalescing getters/setters.

## Control Flow
- A caller allocates and initializes L2 state with `qed_l2_alloc()` and `qed_l2_setup()`, then frees it through `qed_l2_free()` when the hwfn is torn down.
- Queue setup starts by converting common queue parameters to a `struct qed_queue_cid` using `qed_eth_queue_to_cid()`, then posts RX or TX start ramrods with `qed_eth_rxq_start_ramrod()` or `qed_eth_txq_start_ramrod()`. Stop calls use the opaque queue handle and release the CID on successful stop.
- Vport start/update/stop functions consume the start/update parameter structs and encode them into firmware slowpath ramrods or VF mailbox requests in the implementation.
- Filter functions consume unicast, multicast, and accept-flag structures and submit matching firmware filter or vport-update operations.
- Statistics functions fill or reset `struct qed_eth_stats` for the device, with `qed_get_vport_stats_context()` allowing callers to specify whether the call is atomic.
- aRFS functions configure global search mode and individual ntuple filters; coalescing functions read or write queue-specific moderation values through a queue CID.

## Dependencies
- Includes Linux type, I/O, kernel, and slab headers, the public QED Ethernet interface, and internal QED hardware/SPQ headers.
- Depends on common QED types such as `struct qed_hwfn`, `struct qed_dev`, `struct qed_ptt`, `struct qed_spq_comp_cb`, `enum spq_mode`, `struct qed_sb_info`, `struct qed_queue_start_common_params`, `struct qed_rxq_start_ret_params`, `struct qed_txq_start_ret_params`, `struct qed_eth_stats`, and `struct qed_ntuple_filter_params`.
- Constants such as `QED_RSS_IND_TABLE_SIZE`, `QED_RSS_KEY_SIZE`, `ETH_ALEN`, and filter-config enums are provided by included public or internal QED headers.

## Integration Points
- Included by `qed_l2.c` and by other QED modules that need to start Ethernet queues, manipulate vports, install filters, or access queue coalescing/statistics.
- Queue handles are intentionally opaque to higher layers but internally preserve the owning hwfn, absolute firmware IDs, VF metadata, and queue type for later operations.
- Vport/filter/RSS structures mirror firmware ramrod concepts while giving the protocol-facing operation table a driver-owned internal format.
- SR-IOV integration is represented by `struct qed_queue_cid_vf_params` and legacy VF flags that alter CID and producer handling.

## Risks
- Many structure fields are paired update/value flags. Callers must set both correctly or firmware will ignore intended changes or apply stale values.
- `struct qed_rss_params.rss_ind_table` stores `void *` queue handles that must actually be valid `struct qed_queue_cid *` values when the implementation programs firmware queue IDs.
- `MAX_QUEUES_PER_QZONE` is tied to `unsigned long` bit width; queue-zone usage tracking assumes the implementation never needs more simultaneous queue CIDs per zone than this constant.
- `QED_QUEUE_CID_SELF` and VF metadata fields are sentinel-driven; misuse can release PF CIDs incorrectly or skip VF-specific producer/CID behavior.
- Filter opcodes and unicast types expose more combinations than every protocol wrapper validates; callers need to understand which move/replace/flush operations are supported in their context.
- Coalescing setter/getter prototypes require a live PTT and queue CID; using stale queue handles after stop is unsafe.

## Test/Build Signals
- Compile all internal users after changes to this header because it carries many cross-module structure contracts.
- Build PF and VF configurations, including legacy VF support, to validate queue-CID fields and VF parameter paths.
- Exercise vport update calls with every update flag toggled independently to catch missing flag/value pair handling.
- Test RSS programming with valid and null queue handles, different table sizes, and all advertised RSS capability bits.
- Test filter structures for MAC-only, VLAN-only, MAC/VLAN, tunnel/inner variants, multicast at `QED_MAX_MC_ADDRS`, and invalid opcode/type combinations.
- Test coalescing setters/getters before and after queue stop to ensure callers do not retain invalid handles.
