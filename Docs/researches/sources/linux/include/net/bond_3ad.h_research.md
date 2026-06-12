# Research: sources/linux/include/net/bond_3ad.h

## Purpose

This header defines the IEEE 802.3ad/LACP bonding mode interface. It provides packed LACP and marker PDU layouts, state-machine enums, per-bond and per-slave 802.3ad state, statistics, and exported functions used by the main bonding driver.

## Important APIs/data structures

- `PKT_TYPE_LACPDU`, `AD_TIMER_INTERVAL`, `AD_LACP_SLOW`, and `AD_LACP_FAST` define protocol constants and timing.
- `mac_addr_t` wraps an Ethernet address for packed LACP structures.
- `rx_states_t`, `periodic_states_t`, `mux_states_t`, `tx_states_t`, and `churn_state_t` model the standard LACP state machines.
- `lacpdu_t` and `lacpdu_header_t` define the slow-protocol Ethernet LACPDU wire format.
- `bond_marker_t` and `bond_marker_header_t` define marker protocol wire payloads.
- `struct bond_3ad_stats` tracks LACPDU and marker receive/transmit/error counters with `atomic64_t`.
- `aggregator_t` describes an aggregation group, including actor/partner keys, system identifiers, active status, and linked ports.
- `port_t` stores actor/partner parameters, state-machine states and timers, churn counters, slave pointer, RCU aggregator pointer, marker transaction id, and the cached LACPDU to transmit.
- `struct ad_bond_info` and `struct ad_slave_info` embed 802.3ad state into `struct bonding` and `struct slave`.

## Control flow

Main bonding code initializes 802.3ad mode with `bond_3ad_initialize()`, binds/unbinds slaves with `bond_3ad_bind_slave()` and `bond_3ad_unbind_slave()`, and runs protocol state transitions from `bond_3ad_state_machine_handler()`. Link, speed, duplex, LACP rate, active/passive mode, and actor settings changes call the corresponding update handlers. Received LACPDUs enter through `bond_3ad_lacpdu_recv()`, while carrier state and active aggregator information are exposed through `bond_3ad_set_carrier()` and `bond_3ad_get_active_agg_info()`.

## Dependencies

The header includes byteorder, skb, netdevice, and Ethernet definitions. It forward-declares `struct slave`, `struct bonding`, `struct ad_info`, and `struct port`, and later integrates with full bonding types through embedded `ad_bond_info` and `ad_slave_info`. It uses packed wire structures, RCU annotations, atomic counters, and workqueue callback types.

## Integration points

`bonding.h` includes this header and embeds `struct ad_bond_info` into each bond plus `struct ad_slave_info *` into each slave. The exported functions are the 802.3ad hooks used by bonding attach/detach, monitor work, receive handling, netlink/sysfs option changes, and statistics reporting. `BOND_AD_INFO()` and `SLAVE_AD_INFO()` provide direct access macros for the embedded mode-specific state.

## Risks

PDU structures are wire format and must remain packed and standard-compliant. State-machine fields, timers, and aggregator pointers are concurrency-sensitive; the aggregator pointer is RCU-protected and the main bonding lock comments in `bonding.h` make mode locking relevant. Churn state descriptions depend on enum values staying aligned with the string table. Link aggregation behavior can regress if actor/partner keys, port state bits, or active aggregator selection semantics drift.

## Test/build signals

Builds should cover 802.3ad bonding mode with LACP enabled and ensure packed PDU definitions compile across architectures, including the IA-64 packing branch. Functional tests should exercise slave bind/unbind, LACP slow/fast rate changes, link changes, active aggregator selection, LACPDU receive handling, marker statistics, and netlink/stat dump sizing through `bond_3ad_stats_size()` and `bond_3ad_stats_fill()`.
