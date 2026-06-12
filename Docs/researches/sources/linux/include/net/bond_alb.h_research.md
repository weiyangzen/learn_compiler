# Research: sources/linux/include/net/bond_alb.h

## Purpose

This header defines the adaptive load balancing interfaces for bonding modes TLB and ALB. It declares transmit and receive load-balancing hash-table state, timing constants, and mode-specific functions used by the main bonding code.

## Important APIs/data structures

- `ALB_TIMER_TICKS_PER_SEC`, `BOND_TLB_REBALANCE_INTERVAL`, `BOND_ALB_DEFAULT_LP_INTERVAL`, and related macros convert configured intervals into monitor ticks.
- `TLB_HASH_TABLE_SIZE` and `RLB_HASH_TABLE_SIZE` are fixed at 256, with null indices represented by `TLB_NULL_INDEX` and `RLB_NULL_INDEX`.
- `struct tlb_client_info` tracks a transmit client assignment: selected slave, current byte count, previous load history, and per-slave linked-list indices.
- `struct rlb_client_info` tracks receive-side client IP/MAC associations, used-entry list links, source-IP collision-chain links, VLAN id, assignment flag, need-to-transmit flag, and selected slave.
- `struct tlb_slave_info` stores each slave's TLB client list head and aggregate load.
- `struct alb_bond_info` owns dynamically allocated TLB/RLB tables, rebalance counters, learning-packet counters, receive hash state, retry/delay counters, promiscuity handling, and rebalance flags.
- API declarations cover initialization, deinitialization, slave setup, link/active changes, transmit selection, monitor work, MAC address changes, and VLAN cleanup.

## Control flow

A bond using TLB/ALB initializes mode state through `bond_alb_initialize()` and tears it down with `bond_alb_deinitialize()`. Each slave is added or removed with `bond_alb_init_slave()` and `bond_alb_deinit_slave()`. Transmit paths call `bond_tlb_xmit()` or `bond_alb_xmit()`, which rely on `bond_xmit_tlb_slave_get()` or `bond_xmit_alb_slave_get()` to choose a slave. Periodic maintenance runs through `bond_alb_monitor()`, updating load history, rebalancing, learning packets, RLB retry state, and promiscuity timeout.

## Dependencies

The file includes Ethernet address definitions and forward-declares `struct bonding` and `struct slave`. Function prototypes also rely on `struct sk_buff`, `struct net_device`, `struct work_struct`, and `netdev_tx_t` being available from inclusion context. Runtime behavior depends on bonding parameters such as `lp_interval`.

## Integration points

`bonding.h` includes this header, embeds `struct alb_bond_info` in each bond, and embeds `struct tlb_slave_info` in each slave. Bonding transmit paths, link-change paths, active-slave changes, workqueue maintenance, MAC address updates, and VLAN removal all call into this API. `BOND_ALB_INFO()` and `SLAVE_TLB_INFO()` provide direct access to mode-specific state.

## Risks

The hash tables use fixed 256-entry index fields and comments state the size must not shrink because the key hash table is byte-wide. RLB collision handling intentionally replaces old entries on some collisions, so stale IP/MAC associations and update ordering are correctness risks. Learning packet intervals and rebalance timers must avoid zero divisors. Mode locking is important because `alb_bond_info` contains mutable shared hash tables.

## Test/build signals

Build coverage should include TLB and ALB modes and verify the header compiles where `netdev_tx_t` and workqueue types are in scope. Functional tests should cover initialization failure cleanup, slave add/remove, transmit slave selection, dynamic load rebalance, active change failover, learning packet emission, RLB retry handling, MAC address change behavior, and VLAN cleanup.
