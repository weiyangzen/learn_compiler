# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_rep.c

## Purpose

`en_rep.c` implements mlx5 Ethernet representor netdevices for eswitch vports. It provides the representor auxiliary driver, loads/unloads uplink and VF/SF representor profiles, builds representor netdev operations and ethtool hooks, manages representor RX/TX profile resources, creates forwarding rules from representor SQs back to vports, handles uplink-representor TC/offload enablement, and connects eswitch representor events to Linux netdevs.

## Important APIs and Data Structures

- `mlx5e_netdev_ops_rep` is the representor-specific netdev ops table. It uses common mlx5e transmit and MTU helpers but representor-specific open/close, TC setup, stats, offload stats, carrier changes, and fixed MAC setter.
- `mlx5e_rep_ethtool_ops` exposes driver info, link, stats, ring parameters, channels, coalescing, per-queue coalescing, and RSS size queries by delegating to common mlx5e ethtool helpers.
- `mlx5e_rep_profile` describes a regular vport representor profile with one TC, representor RX/TX init, representor stats groups, representor RX handlers, and a max-channel limit based on available TIRs.
- `mlx5e_uplink_rep_profile` describes the uplink representor profile. It uses the uplink netdev, supports max mlx5 TCs, uses broader NIC-like stats groups, updates carrier, initializes uplink-specific RX/TX resources, and enables TC/offload bridge/lag/notifier integration.
- `struct mlx5e_rep_priv` comes from `en_rep.h`; this file allocates it in `mlx5e_vport_rep_load()`, stores it in `rep->rep_data[REP_ETH].priv`, and uses it for `rep`, `netdev`, `root_ft`, `vport_rx_rule`, `vport_sqs_list`, `send_to_vport_meta_rule`, TC hash, reporter, and uplink-private state.
- `struct mlx5e_rep_sq` and `struct mlx5e_rep_sq_peer` track per-SQ send-to-vport flow rules and peer-eswitch rules. The `xarray sq_peer` is keyed by peer VHCA ID.
- Important exported or cross-file APIs include `mlx5e_rep_init()`, `mlx5e_rep_cleanup()`, `mlx5e_rep_activate_channels()`, `mlx5e_rep_deactivate_channels()`, `mlx5e_is_uplink_rep()`, `mlx5e_eswitch_uplink_rep()`, `mlx5e_eswitch_vf_rep()`, `mlx5e_rep_has_offload_stats()`, `mlx5e_rep_get_offload_stats()`, and `mlx5e_rep_bond_update()`.

## Control Flow

Representor support registers through `mlx5e_rep_init()`, which registers an auxiliary driver named `eth-rep`. Probe obtains `mdev->priv.eswitch` and calls `mlx5_eswitch_register_vport_reps()` with `rep_ops`; remove unregisters those vport representor ops. The eswitch then calls `rep_ops.load`, `unload`, `get_proto_dev`, and `event` for individual representors.

`mlx5e_vport_rep_load()` allocates `struct mlx5e_rep_priv`, stores the eswitch rep pointer, attaches it to `rep->rep_data[REP_ETH].priv`, initializes the vport SQ list, and dispatches to uplink or VF/SF load. On failure, it frees the representor private object. Unload recovers `rpriv`, finds the netdev, and either converts the uplink netdev back to the NIC profile or unregisters/detaches/destroys a VF representor netdev, then frees `mlx5e_rep_priv`.

Uplink representor load reuses the existing uplink netdev from mlx5 core, stores it in `rpriv`, and changes the netdev profile to `mlx5e_uplink_rep_profile`. Uplink unload may unregister the netdev unless the switchdev-to-legacy path requests ifindex preservation, then calls `mlx5e_netdev_attach_nic_profile()` to return the uplink to normal NIC operation.

VF/SF representor load creates a fresh netdev with `mlx5e_create_netdev()`, builds representor netdev ops/features, binds `priv->profile` and `priv->ppriv`, initializes the profile, attaches resources, associates devlink port/reporters when available, and registers the netdev. The error path reverses reporter creation, detach, profile cleanup, and netdev free.

Representor open and close are profile-aware wrappers around common `mlx5e_open_locked()` and `mlx5e_close_locked()`. `mlx5e_rep_open()` opens channels under `state_lock`, then sets the eswitch vport admin state up and turns carrier on if that command succeeds. `mlx5e_rep_close()` sets vport admin down before common close.

Channel activation for representors adds forwarding rules. `mlx5e_rep_activate_channels()` calls `mlx5e_add_sqs_fwd_rules()` and `mlx5e_rep_add_meta_tunnel_rule()`. SQ forwarding collects channel SQNs, plus uplink-only XDP and redirect SQs and optional PTP SQs, then calls `mlx5e_sqs2vport_start()`. That function creates one send-to-vport rule per SQ and, if devcom peers are ready, creates peer-eswitch rules too. Deactivation deletes the meta tunnel rule and all SQ forwarding rules through `mlx5e_sqs2vport_stop()`.

Representor RX initialization starts with `mlx5e_init_rep_rx()`: initialize L2 flow steering address state, open a drop RQ, create RX resources, create a representor TTC table, create the root flow table, create the vport RX rule, and initialize ethtool steering. Non-uplink representors use their TTC table as root; uplink representors create an offloads namespace empty root table for auto-chaining. Cleanup tears down ethtool steering, vport RX rule, root FT, TTC, RX resources, and drop RQ. Uplink RX additionally creates q-counters, initializes internal-port RX support, and sets up `mpesw_work`.

Representor TX initialization starts with neighbor tracking for all reps. Uplink reps additionally initialize representor TC state, tunnel entropy, representor bonding, and a netdevice notifier; all reps initialize the TC hash table. Cleanup reverses the TC hash, uplink TC/bond/notifier state, and neighbor state.

Uplink enable configures IPsec, MTU bounds and port MTU, enables representor TC, sets uplink admin state to auto if supported, attaches LAG netdev, registers mlx5 notifier callbacks, initializes DCB app state, initializes representor bridge support, requests HW TC, opens the netdev if it is running, resets UDP tunnel offload notifications, and attaches the device. Disable closes/detaches the netdev, schedules RX-mode cleanup, tears down bridge/DCB/notifier/TC/LAG/VXLAN/IPsec state.

Eswitch pair/unpair events maintain peer forwarding rules. `mlx5e_vport_rep_event_pair()` walks active `vport_sqs_list`, creates send-to-vport rules on the peer eswitch, and stores them in each SQ xarray by peer VHCA ID. On failure it calls the unpair helper for rollback. Unpair deletes matching peer rules and xarray entries.

## Dependencies

This file depends on Linux DIM, debugfs, mlx5 flow steering, netdev locks, switchdev, packet classifier/action APIs, devlink, ethtool, xarray, and notifier/workqueue APIs. Local mlx5e dependencies include `eswitch.h`, `en.h`, `en/dim.h`, `en_rep.h`, `en/params.h`, `en/txrx.h`, `en_tc.h`, representor TC/neigh/bridge headers, devlink helpers, flow steering core, mlx5 library helpers, devcom, VXLAN, tracepoints, vNIC health reporter, IPsec, internal-port support, PTP, and ethtool flow steering.

Hardware and eswitch integration uses `mlx5_eswitch_*` send-to-vport/meta/vport RX rule APIs, vport admin state commands, vport and aggregate q-counter queries, flow-table creation/destruction, `mlx5_create_ttc_table()`, offloads/kernel flow namespaces, mlx5 notifier registration, LAG netdev attachment, VXLAN reset, and devcom peer iteration.

## Integration Points

- `en_main.c` calls `mlx5e_rep_init()`/`mlx5e_rep_cleanup()` and uses representor channel activation/deactivation hooks for vport reps.
- The eswitch subsystem calls `rep_ops` to load, unload, pair, unpair, and retrieve protocol netdevs.
- Uplink profile switching integrates with `mlx5e_netdev_change_profile()` and `mlx5e_netdev_attach_nic_profile()` so the physical uplink netdev can move between NIC and switchdev representor roles.
- TC offload integration runs through `mlx5e_rep_setup_tc`, `mlx5e_rep_tc_init/cleanup/enable/disable`, netdevice event registration, TC hash initialization, tunnel entropy, action stats, internal ports, and bridge initialization.
- Neighbor and tunnel encapsulation state are initialized here through `mlx5e_rep_neigh_init()` and cleaned with the representor TX path; the concrete data structures are declared in `en_rep.h`.
- Devlink port health integration creates a per-representor vNIC reporter that diagnoses vport counters.
- Stats integration provides representor-specific software/vport stats for VF reps and broader NIC-style groups for uplink reps.

## Risks

- SQ forwarding rule lifetime is coupled to channel activation, peer eswitch events, devcom locking, and xarray entries. Partial failures must delete both local and peer send-to-vport rules or packets may be misrouted and flow handles leaked.
- Uplink profile switching intentionally preserves the uplink netdev in some switchdev transitions. Incorrect unregister/profile-change ordering can leak offloaded rules or break ifindex preservation.
- Representor RX setup has different root table behavior for uplink and non-uplink reps. Mistakes in TTC/root FT/vport RX rule ordering can blackhole traffic or break bypass/ethtool chaining.
- The uplink enable/disable path touches IPsec, TC, DCB, bridge, LAG, notifier, VXLAN, and running-netdev state. Missing reverse cleanup can leave global notifiers or offload state after profile detach.
- `mlx5e_rep_add_meta_tunnel_rule()` stores `send_to_vport_meta_rule` but delete does not null the field. Repeated activation/deactivation depends on higher-level sequencing preventing double delete.
- Representor stats flip vport counter directions and query optional q-counter aggregation capabilities. Counter interpretation can regress if firmware field semantics or vport numbering assumptions change.
- Event pair/unpair code keys peers by VHCA ID. Duplicate or changing VHCA IDs would collide in the xarray and corrupt peer rule tracking.

## Test and Build Signals

- Build with `CONFIG_MLX5_ESWITCH` and switchdev/TC options enabled to compile the representor auxiliary driver, netdev ops, TC setup, offload stats, and bridge paths.
- Runtime smoke should cover switching eswitch mode to switchdev and back, verifying uplink profile changes, VF/SF representor netdev creation/registration/removal, and devlink port reporter creation/destruction.
- Open/close tests should confirm vport admin state transitions, carrier behavior, channel activation, SQ forwarding rule creation, meta tunnel rule creation, and full cleanup on close.
- Traffic tests should validate VF representor forwarding, uplink representor forwarding, XDP-enabled uplink representor SQ forwarding, PTP TX SQ forwarding, and peer eswitch pair/unpair in multi-device/devcom scenarios.
- TC offload tests should exercise representor `ndo_setup_tc`, uplink TC enable/disable, neighbor/encap handling, bridge offloads, tunnel offloads, and profile detach with active or recently removed offloaded rules.
- Stats tests should check ethtool strings/counts/stats, representor software stats, vport counters, optional loopback counters, aggregate out-of-buffer q-counter, and `IFLA_OFFLOAD_XSTATS_CPU_HIT`.
