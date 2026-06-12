# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_main.c

## Purpose
`en_main.c` is the module and auxiliary-driver entry point for the mlx4 Ethernet driver. It validates module parameters, builds the per-device Ethernet profile, registers with mlx4 core as an Ethernet auxiliary driver, creates one netdev per Ethernet port, handles core events, and tears device-level resources down on removal.

## Important APIs/data structures
The file defines module parameters `udp_rss`, `pfctx`, `pfcrx`, and `inline_thold`, plus module metadata and `mlx4_en_adrv`. Important functions are `en_print()`, `mlx4_en_update_loopback_state()`, `mlx4_en_probe()`, `mlx4_en_remove()`, `mlx4_en_event()`, `mlx4_en_verify_params()`, `mlx4_en_init()`, and `mlx4_en_cleanup()`. The main state object is `struct mlx4_en_dev`, which stores the mlx4 core device pointer, PD/UAR/MR resources, profile, per-port netdev pointers, notifiers, workqueue, state lock, and capability-derived flags.

## Control flow
Module initialization validates parameters, initializes the PTYS-to-ethtool link-mode map, and registers `mlx4_en_adrv`. Probe allocates `mlx4_en_dev`, allocates a protection domain and UAR, maps the UAR page, allocates and enables a memory region, fills the profile from parameters and capabilities, chooses RX ring counts, creates a private workqueue, registers an mlx4 event notifier, then calls `mlx4_en_init_netdev()` for every Ethernet port. Removal unregisters the notifier, marks the device down, destroys each netdev, destroys the workqueue, frees MR/UAR/PD resources, unregisters the netdev notifier if present, and frees `mdev`.

## Dependencies
This file depends on mlx4 core auxiliary-device registration, mlx4 PD/UAR/MR APIs, mlx4 event notifiers, and core capability fields. It calls `mlx4_en_set_num_rx_rings()` from `en_rx.c`, `mlx4_en_init_netdev()`, `mlx4_en_destroy_netdev()`, and `mlx4_en_netdev_event()` from `en_netdev.c`, `mlx4_en_change_mcast_lb()` from `en_resources.c`, and `mlx4_en_init_ptys2ethtool_map()` from `en_ethtool.c`.

## Integration points
`mlx4_en_probe()` is the bridge from mlx4 core device discovery to Linux netdev registration. `mlx4_en_event()` converts core port-up and port-down events into queued per-netdev link-state work, avoiding direct link changes in notifier context. `mlx4_en_update_loopback_state()` is shared by feature toggles and self-tests; it updates WQE control flags, receive filtering flags, hardware-loopback flags, and optionally existing RSS QPs.

## Risks
Probe error paths must unwind PD, UAR, ioremap, MR, and workqueue allocations in the exact reverse order. Module parameters are global but copied into per-port profiles, so validation must run before profiles are built. Event handling assumes `param` is a port pointer for all events except the explicitly exempted global events. Loopback-state changes iterate RX rings under `state_lock`; callers must not hold conflicting locks.

## Test/build signals
Build signals include successful module compilation and resolution of auxiliary-driver, notifier, MR, UAR, and netdev symbols. Runtime signals include module load/unload, probe logs, one netdev per Ethernet port, correct handling of invalid module parameters, link event work scheduling, and clean removal without lingering workqueue tasks or netdev pointers.
