# Research: sources/linux/drivers/net/ethernet/netronome/nfp/abm/main.c

## Purpose
`abm/main.c` is the application entry point for the NFP Advanced Buffer Management NIC app. It initializes ABM-wide state, allocates per-vNIC ABM links, manages PF and physical-port representors for switchdev mode, routes TC setup to ABM qdisc/classifier handlers, exposes ABM stats, and registers the `app_abm` type with the NFP app framework.

## Important APIs/Data Structures
`nfp_abm_portid()` encodes representor type and ID into ABM port IDs. `nfp_abm_setup_tc()` dispatches root qdisc, MQ, RED, GRED, and classifier block setup to ABM helpers. Per-link state is represented by `struct nfp_abm_link` allocated in `nfp_abm_vnic_alloc()`, with fields such as `abm`, `vnic`, `id`, queue counts, DSCP map list, priority map, qdisc radix tree, and queue base initialized through `ctrl.c`. `app_abm` is the `struct nfp_app_type` exported to the NFP app framework.

## Control Flow
`nfp_abm_init()` validates ETH table and MAC stats prerequisites, allocates `struct nfp_abm`, discovers firmware ABM control addresses, allocates threshold/action tracking arrays, resets firmware queue management to legacy-safe defaults, and allocates representor tables for physical ports and PF ports. For each vNIC, `nfp_abm_vnic_alloc()` allocates the link object, initializes DSCP map state, reads queue parameters, allocates priority-map storage, configures the ETH port up, preserves destination cache behavior, assigns a persistent MAC via NSP hwinfo lookup when available, and initializes the qdisc radix tree.

Switchdev mode set enables queue management and spawns both physical and PF representors for each ABM link. Legacy mode kills all ABM representors and disables queue management. Cleanup returns to legacy mode, frees representor tables, threshold/action arrays, and ABM state.

## Dependencies
The file depends on NFP app framework types, NFP PF/vNIC lists, representor allocation/registration, port allocation and PHY port initialization, NSP hwinfo lookup, netdev/RTNL/RCU synchronization, ABM control functions from `ctrl.c`, and ABM qdisc/classifier helpers declared in `main.h`.

## Integration Points
The exported `app_abm` object integrates with the NFP app framework through init/clean, vNIC allocation/free/init, port stats callbacks, TC setup, devlink e-switch mode get/set, and representor lookup callbacks. It integrates with devlink switchdev mode, TC offload, ethtool stats string/value callbacks, NSP persistent MAC generation, and NFP representor/port infrastructure.

## Risks
Switchdev transition must create two representors per vNIC and unwind all representors plus queue-management enablement on any failure. RCU pointer assignment and RTNL locking must stay paired with `synchronize_rcu()` before freeing representors. Persistent MAC lookup has several fallback paths to random MACs. ABM init assumes ETH table count equals `max_data_vnics` and requires a MAC stats BAR. Cleanup warns if per-link qdisc radix trees are not empty.

## Test/Build Signals
Build signals require `CONFIG_NFP_APP_ABM_NIC` and the NFP representor, port, NSP, devlink, and TC infrastructure. Runtime signals include ABM app initialization, firmware reset to legacy queue-management state, per-vNIC link allocation with priority-map update when priority support exists, devlink switch to switchdev creating physical and PF representors, TC qdisc/classifier setup routing through ABM handlers, ethtool stats exposing `qN_no_wait` and `qN_delayed`, and cleanup returning to legacy mode without qdisc leftovers.
