# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_filter.c

## Purpose

`qede_filter.c` implements QEDE receive filtering and classifier support. It handles aRFS filter lifecycle, VLAN filter accounting, MAC and multicast programming, accept-any-VLAN/promiscuous RX mode, RSS parameter construction, UDP tunnel sync, feature interactions, XDP attach reloads, ethtool RX NFC rules, and TC flower drop filters.

## Important APIs and Data Structures

- aRFS structures: `struct qede_arfs_tuple`, `struct qede_arfs_fltr_node`, and `struct qede_arfs`.
- aRFS lifecycle APIs: `qede_alloc_arfs()`, `qede_free_arfs()`, `qede_process_arfs_filters()`, `qede_poll_for_freeing_arfs_filters()`, `qede_arfs_filter_op()`, and optional `qede_rx_flow_steer()`.
- VLAN and MAC APIs: `qede_vlan_rx_add_vid()`, `qede_vlan_rx_kill_vid()`, `qede_configure_vlan_filters()`, `qede_vlan_mark_nonconfigured()`, `qede_set_mac_addr()`, `qede_force_mac()`, and internal unicast/multicast helpers.
- RX mode and RSS APIs: `qede_set_rx_mode()`, `qede_config_rx_mode()`, `qede_fill_rss_params()`, and `qede_udp_ports_update()`.
- Feature/XDP APIs: `qede_fix_features()`, `qede_set_features()`, `qede_set_udp_tunnels()`, and `qede_xdp()`.
- Classifier APIs used by ethtool/TC: `qede_get_cls_rule_all()`, `qede_get_cls_rule_entry()`, `qede_delete_flow_filter()`, `qede_get_arfs_filter_count()`, `qede_add_tc_flower_fltr()`, and `qede_add_cls_rule()`.

## Control Flow

aRFS allocation creates a hash table, bitmap, lock, and optional IRQ CPU rmap. Adding a filter builds or copies a packet header template, DMA maps it, inserts it into the hash table, enables the searcher if this is the first filter, and calls QED `ntuple_filter_config()`. Firmware completion returns through `qede_arfs_filter_op()`, which marks filters valid, retries moved filters, or clears failed ones. Periodic cleanup removes expired or invalid filters and disables the searcher when the last filter is removed.

VLAN add/remove tracks configured and non-configured VLANs against PF/VF filter quotas. When hardware filter credits are exhausted, the driver enables accept-any-VLAN mode through a vport update. When credits become available, `qede_configure_vlan_filters()` tries to program queued VLANs and disables accept-any-VLAN if no longer needed.

RX mode configuration collects secondary unicast addresses under the netdev address lock, replaces the primary MAC filter, adds secondary MACs if within quota, configures multicast bins or multicast-promiscuous mode, adjusts VLAN acceptance for promiscuous mode, and finally calls QED RX-mode configuration.

RSS construction initializes a valid indirection table, random key, and default capabilities when needed, then maps RSS table entries to current RX queue handles. XDP attach uses reload when required and disables incompatible GRO hardware features.

Classifier flow parses ethtool flow specs or TC flower rules into `qede_arfs_tuple`, validates unsupported masks and actions, enforces a single hardware filter mode at a time, allocates a filter node, builds the matching header, enqueues it, and waits/polls for QED configuration.

## Dependencies

- Linux networking headers: netdevice, etherdevice, UDP tunnel support, bit operations, vmalloc, flow dissector/action infrastructure through headers included by `qede.h`, and optional RFS acceleration.
- QEDE private declarations from `qede.h`.
- QED public operations: `filter_config_ucast`, `filter_config_rx_mode`, `vport_update`, `ntuple_filter_config`, `configure_arfs_searcher`, and tunnel configuration.
- Kernel helpers for VLAN lists, hlist tables, DMA mapping, RSS key generation, BPF/XDP program management, and TC flower parsing.

## Integration Points

- Netdev VLAN callbacks and MAC address callbacks call the VLAN/MAC helpers here.
- `qede_set_rx_mode()` schedules slowpath work; `qede_config_rx_mode()` must run with `qede_lock` held.
- Ettool RX NFC in `qede_ethtool.c` calls the classifier query/add/delete functions.
- TC flower offload calls `qede_add_tc_flower_fltr()` for supported drop filters.
- QED VF bulletin handling calls `qede_force_mac()` and `qede_udp_ports_update()` through Ethernet callbacks.
- UDP tunnel sync updates QED tunnel configuration based on kernel tunnel tables.

## Risks

- aRFS state is split between `qede_lock`, `arfs_list_lock`, firmware callbacks, delayed work, and optional RFS expiry; race discipline is critical.
- Hardware supports one filter profile mode at a time; mixing incompatible ethtool/TC rules is rejected but state drift would break matching.
- VLAN quota fallback to accept-any-VLAN broadens receive acceptance and must be disabled again when exact filters suffice.
- RX mode allocation uses atomic context for address snapshots; allocation failure leaves old filters until the next successful configuration.
- XDP/GRO/MTU feature interactions can require reloads and feature masking.
- TC flower and ethtool parsing intentionally supports a limited set of IPv4/IPv6 TCP/UDP masks/actions; unsupported fields must fail cleanly.

## Test and Build Signals

- Build coverage should include `CONFIG_RFS_ACCEL` enabled and disabled, because significant aRFS code is conditional.
- Runtime validation should cover unicast and multicast address changes, promiscuous mode, VLAN add/remove beyond filter quota, RSS initialization, UDP tunnel table sync, XDP attach/detach, and feature toggles.
- Ettool tests should cover adding, listing, querying, and deleting RX NFC rules, including duplicate and out-of-range locations.
- TC tests should cover supported IPv4/IPv6 TCP/UDP drop rules and unsupported actions/masks.
- Firmware callback testing should verify `qede_arfs_filter_op()` success and failure paths and cleanup timeout handling.
