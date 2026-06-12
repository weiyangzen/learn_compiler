# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_main.c

## Purpose

`en_main.c` is the primary Ethernet netdev implementation for the Mellanox/NVIDIA mlx5 driver. It builds the NIC-facing `net_device`, owns the default NIC `mlx5e_profile`, allocates and tears down RX/TX/CQ/channel resources, handles open/close and profile switching, wires netdev operations, validates feature/MTU/XDP changes, manages carrier/statistics work, and registers the mlx5 Ethernet auxiliary driver. It also calls into representor support by registering `mlx5e_rep_init()` after the NIC auxiliary driver and by invoking representor channel activation hooks when `priv->ppriv` identifies a vport representor.

## Important APIs and Data Structures

- `struct mlx5e_profile mlx5e_nic_profile` defines the NIC profile contract: `init`, `cleanup`, `init_rx`, `cleanup_rx`, `init_tx`, `cleanup_tx`, `enable`, `disable`, `update_rx`, `update_stats`, `update_carrier`, RX handlers, max TC, stats groups, and feature bits.
- `struct net_device_ops mlx5e_netdev_ops` maps Linux netdev callbacks to mlx5e implementations: open/stop, xmit, TC setup, queue selection, stats, rx-mode, MAC/VLAN, feature changes, MTU, TX maxrate, feature checks, TX timeout, XDP, bridge/VF operations under eswitch config, hardware timestamping, and queue memory operations.
- Queue/resource types are orchestrated through `struct mlx5e_rq`, `struct mlx5e_txqsq`, `struct mlx5e_icosq`, `struct mlx5e_xdpsq`, `struct mlx5e_cq`, `struct mlx5e_channel`, and `struct mlx5e_channels`. These are mostly defined in headers, while this file provides allocation, create/modify/destroy, activate/deactivate, and close/open flows.
- `struct mlx5e_params` is the central runtime configuration object. It drives RQ/SQ sizes, number of channels, packet merge mode, XDP program, CQ moderation, MTU, mqprio, PTP RX, feature private flags, and XSK state.
- `struct mlx5e_priv` is initialized by `mlx5e_priv_init()` with `mdev`, `netdev`, max channel count, workqueue, state lock, selected queue state, TX queue lookup arrays, stats arrays, and scheduled work items.
- Hardware command wrappers include `mlx5e_create_rq()`, `mlx5e_modify_rq_state()`, `mlx5e_create_sq()`, `mlx5e_modify_sq()`, `mlx5e_create_cq()`, `mlx5e_modify_cq_*()`, q-counter allocation, and MTU/vport admin helpers.
- Public or cross-file entry points include `mlx5e_check_fragmented_striding_rq_cap()`, `mlx5e_update_carrier()`, `mlx5e_queue_update_stats()`, `mlx5e_create_rq()`, `mlx5e_flush_rq()`, `mlx5e_destroy_rq()`, `mlx5e_open_rq()`, `mlx5e_close_rq()`, `mlx5e_open_txqsq()`, `mlx5e_close_txqsq()`, `mlx5e_open_channels()`, `mlx5e_close_channels()`, `mlx5e_safe_switch_params()`, `mlx5e_open_locked()`, `mlx5e_close_locked()`, VF configuration helpers, `mlx5e_change_mtu()`, timestamp helpers, `mlx5e_create_netdev()`, `mlx5e_attach_netdev()`, `mlx5e_detach_netdev()`, profile-change helpers, `mlx5e_init()`, and `mlx5e_cleanup()`.

## Control Flow

Driver registration starts at `mlx5e_init()`, which prepares ethtool mapping, registers the Ethernet auxiliary driver, then registers representor support through `mlx5e_rep_init()`. Probe enters `mlx5e_probe()`, initializes scalable device state with `mlx5_sd_init()`, selects the actual auxiliary device, and calls `_mlx5e_probe()`. `_mlx5e_probe()` creates devlink state, creates the NIC netdev, builds netdev features/ops, initializes the NIC profile, resumes resources, registers the netdev, updates features, initializes DCB application state, and publishes the uplink netdev pointer to mlx5 core.

Profile initialization flows through `mlx5e_nic_init()`: build NIC params, attach VXLAN info, initialize timestamp state, create debugfs and flow steering, initialize PSP/TLS where available, and create health reporters. `mlx5e_attach_netdev()` is the main attach path after a profile exists. It clears destroying state, validates firmware SQ size capability, recalculates channel limits, sets real queue counts and default XPS, initializes TX then RX profile resources, runs profile `enable`, and refreshes netdev features. Detach reverses this through profile `disable`, workqueue flush, RX/TX cleanup, queue reset, and stats work cancellation.

Opening a netdev goes through `mlx5e_open()`, which locks `state_lock`, calls `mlx5e_open_locked()`, and sets port admin state up. `mlx5e_open_locked()` prepares selected queue params, marks `MLX5E_STATE_OPENED`, opens all channels, updates RX routing through the active profile, applies queue selection, activates private channels, applies traps, updates carrier, and queues stats. Close clears traps and opened state, drops carrier, deactivates private channels, and closes channels, while `mlx5e_close()` also sets port admin state down.

Channel creation is layered. `mlx5e_open_channels()` allocates the channel pointer array, opens each channel, optionally opens PTP and HTB QoS queues, then updates health channel state. `mlx5e_open_channel()` chooses the scalable-device mdev/vector/cpu, allocates channel stats and channel parameter storage, builds channel params, initializes `struct mlx5e_channel`, adds NAPI, opens queues, and optionally opens AF_XDP resources. `mlx5e_open_queues()` opens ICOSQ CQ, TX CQs, XDP redirect SQ, RX CQ, RQ-XDP CQ, async ICOSQ, ICOSQ, TX SQs, RX RQ, and XDP SQ in that order; the error path unwinds each opened layer in reverse order.

RQ lifecycle starts with `mlx5e_open_rq()`: set SHAMPO state if packet merge requires it, allocate the RQ software structures, create the hardware RQ, transition RST to RDY, set checksum/compression flags, and configure RX DIM. `mlx5e_alloc_rq()` handles both striding linked-list RQ and cyclic RQ layout, allocates UMR mkeys/drop pages/SHAMPO resources where needed, creates page-pool or XSK memory model registration, and preinitializes WQE data segments. RQ close cancels DIM/recovery/timeout work, destroys the hardware RQ, frees outstanding RX descriptors, and frees software resources.

TX SQ lifecycle mirrors this: `mlx5e_open_txqsq()` allocates WQ/storage, creates the hardware SQ in RDY state, applies a saved maxrate, and configures TX DIM. Activation maps the SQ to the netdev TX queue, resets and starts that queue, and records NAPI association. Deactivation clears enabled state, synchronizes against NAPI, stops the queue, and posts a final NOP doorbell if there is room. Close cancels work, destroys the SQ, removes rate-limit state, frees descriptors, and frees software resources.

Dynamic configuration is handled through `mlx5e_safe_switch_params()`. If the device is not opened or reset is not requested, only parameters are swapped and optional preactivation is called. If a reset is needed, it opens a new channel set with new params, swaps active channel state under carrier-off, runs any preactivation hook, updates RX and queue selection, reactivates channels, then closes the old channel set after the hardware ordering requirements are satisfied. This is used by MTU, XDP, timestamp/PTP RX, moderation, queue-size, and feature changes.

Feature and MTU control is guarded by explicit validators. `mlx5e_fix_features()` disables unsupported feature combinations such as LRO/HW-GRO without striding RQ, with XDP, with active AF_XDP, or with CQE compression; it also strips uplink-representor-only unsupported features. `mlx5e_change_mtu()` validates parameters, XDP multi-buffer constraints, active XSK frame limits, then performs a safe channel switch. `mlx5e_xdp_set()` validates packet merge and MTU constraints, switches params, and either resets channels or swaps BPF programs in-place with RCU/refcount handling.

Suspend/resume and remove use the same attach/detach primitives. Resume recreates mdev resources for each scalable-device component and attaches the netdev. Suspend detaches the netdev and destroys per-mdev resources. Remove unregisters the netdev when needed, safely removes eswitch auxiliary devices, clears the uplink pointer, suspends resources, cleans up the active profile, frees the netdev, and destroys devlink state.

## Dependencies

This file depends heavily on Linux networking and mlx5 core APIs: netdev, NAPI, ethtool, XDP/BPF, AF_XDP, page_pool, DIM, VLAN/tunnel feature checking, bridge/VF ops, hardware timestamping, auxiliary bus, devlink, debugfs, workqueues, mutexes, RCU, and scalable device helpers. Local mlx5e dependencies include `en.h`, `en/dim.h`, `en/txrx.h`, `en_tc.h`, `en_rep.h`, acceleration modules for IPsec/PSP/MACsec/KTLS, VXLAN, clock, port, XDP, EQ, monitor stats, health, params, XSK setup/RX/TX, devlink, PTP, HTB/QoS, traps, devcom, scalable device support, and PCIe congestion events.

It integrates with hardware through mlx5 command helpers for RQ/SQ/CQ creation and modification, q-counter allocation, vport MTU/admin state, port state, lag netdev attachment, notifier registration, flow steering, RX resources, and firmware capability macros. Optional build-time sections are controlled by `CONFIG_MLX5_ESWITCH`, `CONFIG_MLX5_EN_ARFS`, `CONFIG_MLX5_EN_RXNFC`, `CONFIG_MLX5_EN_IPSEC`, and `CONFIG_GENEVE`.

## Integration Points

- Linux netdev core enters via `mlx5e_netdev_ops`, `netdev_stat_ops`, and `netdev_queue_mgmt_ops`.
- The auxiliary bus enters via `mlx5e_driver` with probe/remove/suspend/resume callbacks and ID `MLX5_ADEV_NAME ".eth"`.
- The representor subsystem is registered from `mlx5e_init()` and cleaned from `mlx5e_cleanup()`. Representor detection in normal channel activation/deactivation calls `mlx5e_rep_activate_channels()` and `mlx5e_rep_deactivate_channels()`.
- Profile switching lets the uplink netdev move between NIC and uplink-representor profiles while preserving the netdev object.
- Flow steering integration is via `mlx5e_fs_init()`, `mlx5e_create_flow_steering()`, RX resources, TIR refresh, VLAN tables, RX mode work, and TC NIC init/cleanup.
- Acceleration subsystems plug into build/init/enable/cleanup flows for IPsec, PSP, MACsec, KTLS, PTP, HTB QoS, XSK, XDP, VXLAN/Geneve tunnel features, and traps.
- Firmware and device events enter through notifier blocks for port changes, blocking events, devcom MPV events, and workqueue-delayed carrier/stat updates.

## Risks

- Error unwinding is deep and order-sensitive across CQs, SQs, RQs, NAPI, XSK, PTP, QoS, and flow steering. A missing reverse-step can leak DMA mappings, hardware objects, NAPI registrations, or page-pool/BPF references.
- `state_lock`, RTNL, netdev instance locks, NAPI synchronization, RCU pointer updates, and workqueue cancellation interact in many flows. Incorrect lock ordering or missing synchronization can race feature changes, close/open, XDP swaps, and TX timeout recovery.
- `mlx5e_safe_switch_params()` temporarily swaps `priv->channels`; rollback must restore the old channel set and selected queue state correctly or the netdev can point at invalid queues.
- RQ allocation has separate cyclic, striding, SHAMPO, page_pool, and XSK branches. MTU/headroom/page-size mistakes can surface as DMA or XDP data-corruption bugs.
- Feature validation is spread between `fix_features`, `set_features`, `features_check`, MTU validation, XDP validation, and profile-specific restrictions. New feature combinations need testing across XDP, AF_XDP, CQE compression, HW-GRO/LRO, timestamping, and representor mode.
- Probe/remove/profile-change paths preserve netdev identity in some switchdev transitions. Failing to unregister or detach at the right time can leak offloaded rules or leave notifiers pointing at cleared `priv`.
- Several hardware capability checks gate behavior. Firmware capability drift or incorrect capability assumptions can produce unsupported command sequences.

## Test and Build Signals

- Build coverage should include the mlx5 Ethernet driver with combinations of `CONFIG_MLX5_ESWITCH`, `CONFIG_MLX5_CLS_ACT`, `CONFIG_MLX5_EN_ARFS` or `CONFIG_MLX5_EN_RXNFC`, `CONFIG_MLX5_EN_IPSEC`, and `CONFIG_GENEVE` to cover conditional netdev ops and feature paths.
- Runtime smoke signals include successful auxiliary probe/remove, `register_netdev()`, open/close, suspend/resume, and devlink reload without leaked netdev/profile state.
- Functional checks should exercise MTU changes, channel count/ringparam changes, XDP attach/detach and in-place XDP replacement, AF_XDP pool setup, HW-GRO/LRO toggles, CQE compression, VLAN strip/filter toggles, tunnel offload feature checks, and hardware timestamp configuration.
- Resource checks should watch for failed-open unwind leaks in RQ/SQ/CQ creation, page_pool lifetime, BPF program refcounts, NAPI registration, q-counters, drop RQ, RX resources, flow steering, PTP, QoS, and workqueue cleanup.
- Representor-sensitive signals include switching between legacy and switchdev modes, verifying uplink profile replacement, and confirming `mlx5e_rep_activate_channels()`/`mlx5e_rep_deactivate_channels()` are called only for vport representors.
