# Research: sources/linux/net/bridge/br_cfm.c

## Purpose
`br_cfm.c` implements bridge Connectivity Fault Management support for down MEPs in the port domain. It manages MEP and peer MEP state, registers an Ethernet CFM frame handler, transmits Continuity Check Messages, receives and validates CCMs, tracks peer defects/status, and provides the core operations used by bridge CFM netlink parsing.

## Important APIs and Data Structures
The file operates on `struct br_cfm_mep` and `struct br_cfm_peer_mep` from `br_private_cfm.h`. MEPs are stored in `br->mep_list`; each MEP owns a `peer_mep_list`, TX delayed work, configuration/status fields, RDI state, and CCM sequence counters. Peer MEPs own RX delayed work and continuity-check status.

Core exported operations include `br_cfm_mep_create()`, `br_cfm_mep_delete()`, `br_cfm_mep_config_set()`, `br_cfm_cc_config_set()`, `br_cfm_cc_peer_mep_add()`, `br_cfm_cc_peer_mep_remove()`, `br_cfm_cc_rdi_set()`, `br_cfm_cc_ccm_tx()`, `br_cfm_mep_count()`, `br_cfm_peer_mep_count()`, `br_cfm_created()`, and `br_cfm_port_del()`.

Frame and timer helpers include interval conversion functions, `ccm_frame_build()`, `ccm_frame_tx()`, `ccm_tx_work_expired()`, `ccm_rx_work_expired()`, `ccm_tlv_extract()`, and `br_cfm_frame_rx()`.

## Control Flow
Creating the first MEP with `br_cfm_mep_create()` validates supported domain/direction, ensures the port belongs to the bridge and that a port-domain MEP is unique per port, allocates state, initializes peer list and TX work, registers the CFM frame handler with `br_add_frame()`, and inserts the MEP under RCU.

CC configuration updates in `br_cfm_cc_config_set()` enable or disable peer RX timers as CC becomes active or inactive, copy the new expected MAID/interval, and reset sequence counters. Adding a peer initializes RX delayed work and starts defect monitoring if CC is already enabled.

TX is controlled by `br_cfm_cc_ccm_tx()`. It updates or cancels an existing transmission period, or starts TX delayed work immediately. `ccm_tx_work_expired()` sends a CCM frame, reschedules by expected interval, and stops when the configured period expires.

RX uses the registered `cfm_frame_type` handler. `br_cfm_frame_rx()` ignores disabled ports, finds the MEP for the ingress port, forwards frames above the MEP MD level, consumes invalid or lower-level frames while recording status, validates CCM opcode, MAID, peer MEP ID, expected interval, RDI, sequence number, and TLVs, clears defects on valid reception, resets missed-count state, and notifies bridge link status changes.

Deleting a MEP or deleting a port cancels peer RX work and MEP TX work, removes RCU list entries, frees state with `kfree_rcu()`, and unregisters the CFM frame handler when no MEPs remain.

## Dependencies
The file depends on CFM protocol definitions from `linux/cfm_bridge.h` and `uapi/linux/cfm_bridge.h`, bridge private CFM structures, bridge frame-type registration, bridge port lists, RCU, RTNL locking, delayed work on `system_percpu_wq`, sk_buff construction, Ethernet helpers, jiffies/time conversion, and bridge netlink notifications.

## Integration Points
`br_cfm_netlink.c` parses user netlink attributes and calls these operations. `br_device.c` initializes `br->mep_list` when CFM is enabled. Bridge frame dispatch invokes `br_cfm_frame_rx()` for `ETH_P_CFM` once at least one MEP exists. Bridge port deletion calls `br_cfm_port_del()` to remove MEPs bound to the deleted port.

Status/config dump code in `br_cfm_netlink.c` reads the MEP and peer state maintained here. Notifications use `br_info_notify()` with `RTEXT_FILTER_CFM_STATUS`.

## Risks
CFM state combines RTNL-managed configuration with RCU frame receive paths and delayed work. Incorrect cancellation or pointer clearing can race port deletion, MEP deletion, RX defect timers, or TX work. Frame validation is protocol-sensitive; accepting wrong MAID/level/interval/peer ID would report false health, while over-strict parsing could drop valid OAM traffic.

Only port-domain down MEPs are supported. Netlink callers must receive clear errors for unsupported VLAN domain or up-MEP requests. Sequence tracking uses MEP-level counters, so behavior with multiple peers must be considered carefully when interpreting unexpected sequence status.

## Test and Build Signals
Build requires `CONFIG_BRIDGE_CFM`. Runtime tests should create/delete MEPs, reject unsupported domains/directions and duplicate per-port MEPs, configure CC intervals/MAIDs, add/remove peers, start/stop CCM TX periods, inject valid and invalid CCM frames, observe defect detection after missed intervals, confirm link notifications, and delete bridge ports while CFM work is active. Lockdep and KASAN are useful for RCU/workqueue lifetime issues.
