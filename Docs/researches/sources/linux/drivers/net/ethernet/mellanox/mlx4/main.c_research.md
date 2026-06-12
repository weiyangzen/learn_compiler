# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/main.c

## Purpose

`main.c` is the mlx4 core PCI driver entry point and device lifecycle coordinator for Mellanox ConnectX HCAs. It owns module parameters, devlink parameters, PCI probe/remove/shutdown/error-recovery hooks, firmware startup, HCA initialization, SR-IOV role selection, interrupt vector setup, port sysfs/devlink registration, default counters, bonding/remapping control, and reload/suspend/resume flows.

The file is the bridge between Linux PCI/devlink/module infrastructure and the lower mlx4 resource tables declared in `mlx4.h`. It decides whether a function runs as PF/master or VF/slave, configures firmware-visible profiles, and brings up the internal tables that later Ethernet and InfiniBand clients consume through the mlx4 auxiliary/device registration layer.

## Important APIs and Data Structures

- Module and driver entry points: `mlx4_init()`, `mlx4_cleanup()`, `mlx4_driver`, `mlx4_pci_table`, `MODULE_DEVICE_TABLE()`, and module parameters such as `msi_x`, `num_vfs`, `probe_vf`, `log_num_mgm_entry_size`, `enable_64b_cqe_eqe`, `enable_4k_uar`, `log_num_mac`, `log_mtts_per_seg`, and `port_type_array`.
- Devlink integration: `mlx4_devlink_params`, `mlx4_devlink_ops`, `mlx4_devlink_reload_down()`, `mlx4_devlink_reload_up()`, `mlx4_devlink_param_load_driverinit_values()`, and per-port `mlx4_devlink_port_ops`.
- Device capability setup: `mlx4_dev_cap()`, `mlx4_slave_cap()`, `mlx4_check_port_params()`, `choose_steering_mode()`, `choose_tunnel_offload_mode()`, and `mlx4_validate_optimized_steering()`.
- Firmware/HCA bring-up: `mlx4_init_fw()`, `mlx4_load_fw()`, `mlx4_init_hca()`, `mlx4_init_icm()`, `mlx4_init_cmpt_table()`, `mlx4_setup_hca()`, `mlx4_close_hca()`, and `mlx4_close_fw()`.
- PCI and lifecycle functions: `mlx4_init_one()`, `__mlx4_init_one()`, `mlx4_load_one()`, `mlx4_unload_one()`, `mlx4_remove_one()`, `mlx4_restart_one()`, `mlx4_shutdown()`, `mlx4_suspend()`, `mlx4_resume()`, and PCI AER callbacks.
- Exported service APIs: `mlx4_queue_bond_work()`, `mlx4_change_port_types()`, `mlx4_counter_alloc()`, `mlx4_counter_free()`, `mlx4_get_default_counter_index()`, `mlx4_read_clock()`, `mlx4_get_internal_clock_params()`, paravirtual qkey/GUID helpers, and admin GUID setters/getters.
- Key state comes from `struct mlx4_priv`, `struct mlx4_dev`, `struct mlx4_dev_persistent`, `struct mlx4_dev_cap`, `struct mlx4_profile`, `struct mlx4_port_info`, `struct mlx4_bond`, and bit flags such as `MLX4_FLAG_MASTER`, `MLX4_FLAG_SLAVE`, `MLX4_FLAG_SRIOV`, and `MLX4_FLAG_MSI_X`.

## Control Flow

Module load runs `mlx4_init()`: it validates module parameters, creates the global single-threaded `mlx4_wq`, and registers the PCI driver. PCI probe enters `mlx4_init_one()`, allocates devlink-private `struct mlx4_priv`, allocates persistent state, registers devlink params, and calls `__mlx4_init_one()`.

`__mlx4_init_one()` enables the PCI device, validates VF module-parameter layout, checks BAR availability, requests PCI regions, sets DMA masks, initializes crash dump/catastrophic error support, and then calls `mlx4_load_one()`.

`mlx4_load_one()` is the central bring-up path. It initializes auxiliary-device state, mutexes, command state, and PF/VF role flags. Physical functions claim hardware ownership, reset the HCA, and may enable SR-IOV through `mlx4_enable_sriov()`. Virtual functions start in slave mode. The flow then initializes the command interface, multifunction communication, firmware, HCA caps, ICM memory, MSI-X/EQ tables, steering state, resource tables, default counters, ports, devlink ports, sysfs attributes, device registration, and port sensing.

The HCA path splits by function role. PF/non-slave code queries device caps, chooses steering and tunnel offload mode, builds an HCA profile, maps ICM tables, sends `INIT_HCA`, maps the internal timestamp clock when supported, and validates optimized steering. VF/slave code performs communication-channel reset and VHCR setup in `mlx4_init_slave()`, then populates caps through `mlx4_slave_cap()`.

Cleanup unwinds in reverse. `mlx4_unload_one()` stops sensing, unregisters upper mlx4 devices, closes ports, frees resource trackers, counters, QP/SRQ/CQ/EQ/MR/PD/UAR tables, steering state, multifunction state, HCA/FW mappings, command state, MSI-X, ownership, and auxiliary state. Remove/shutdown/suspend/error paths call this teardown behind devlink/interface-state locking.

Port type changes flow through sysfs or devlink into `__set_port_type()`, which stops sensing, holds `port_mutex`, derives new port types, validates capability constraints, calls `mlx4_change_port_types()`, then restarts sensing. Bonding requests are queued to `mlx4_wq` by `mlx4_queue_bond_work()` and serialized by `bond_mutex`.

## Dependencies

This file depends on Linux PCI, DMA mapping, MSI-X, devlink, module, workqueue, sysfs/device, PM, and PCI error-recovery APIs. It calls firmware command helpers and resource-table APIs declared in `mlx4.h`, plus firmware/profile helpers from `fw.h` and ICM helpers from `icm.h`. It also consumes public mlx4 device definitions from `<linux/mlx4/device.h>`, doorbell definitions, and RDMA IB MTU constants.

Within the listed subset, `main.c` depends heavily on `mlx4.h` for `struct mlx4_priv`, table definitions, command wrapper prototypes, steering structures, bitmap functions, and lifecycle prototypes. It also directly initializes the multicast steering table implemented in `mcg.c` through `mlx4_init_mcg_table()` and `mlx4_cleanup_mcg_table()`.

## Integration Points

- PCI core: `struct pci_driver mlx4_driver` binds supported Mellanox device IDs, handles probe/remove/shutdown, PM, and AER.
- Devlink: exposes runtime/driverinit parameters and driver reload; also registers per-port devlink ports with type-set operations.
- Sysfs: creates `mlx4_portN` and `mlx4_portN_mtu` attributes on the PCI device for port type and IB MTU changes.
- SR-IOV/multifunction: coordinates `num_vfs`, PF loading deferral, VF reset support, master/slave mode, resource tracking, and VHCR communication.
- Upper mlx4 clients: after `mlx4_register_device()`, Ethernet/IB consumers can bind to the initialized core device and use counters, clocks, port info, and resource tables.
- Steering and multicast: chooses A0/B0/DMFS modes and initializes legacy steering lists through `mlx4_init_steering()` plus MCG resources through `mcg.c`.
- Timestamping: maps the internal HCA clock and exports clock parameters to clients when supported.

## Risks

- The bring-up path has many role-sensitive cleanup branches. Any missing unwind can leak ICM, command mailboxes, MSI-X vectors, UAR mappings, or SR-IOV state.
- SR-IOV state is constrained by `SRIOV_VALID_STATE()` and `pf_loading`; incorrect ordering can leave VFs probing before PF resources are ready or can fail to disable SR-IOV on teardown.
- Port type changes unregister and re-register the mlx4 device while closing/reopening ports. This is protected by `port_mutex` and sensing stop/start, but concurrent clients are sensitive to ordering.
- Steering mode and MGM entry-size selection depend on firmware caps and module params. Bad combinations can silently fall back from DMFS to legacy steering or reduce optimized steering.
- MSI-X fallback is asymmetric: multi-function mode rejects INTx, while non-mfunc may retry setup without MSI-X after an interrupt test failure.
- VF/slave initialization assumes master communication-channel compatibility; version mismatch, offline channel, or FLR-in-progress paths return probe deferral or `-EIO`.
- Timestamp support is disabled if HCA clock frequency is zero or mapping fails; upper timestamp consumers must tolerate absent clock capabilities.

## Test/Build Signals

- Build coverage should include `CONFIG_MLX4_CORE`, `CONFIG_PCI_MSI`, `CONFIG_MLX4_DEBUG`, SR-IOV-capable and VF device IDs, and devlink-enabled kernels.
- Probe-time signals include `Initializing <pci>`, firmware query/run messages, MSI-X NOP interrupt test logs, steering mode logs, DMFS high-rate logs, SR-IOV enable/master/slave messages, and port sysfs creation errors.
- Runtime validation signals include successful `devlink reload`, sysfs/devlink port type changes, `mlx4_restart_one()` recovery, suspend/resume, PCI AER callbacks, default counter allocation, and absence of leaked device registration after failed probe.
- Negative tests should exercise invalid module params, unsupported port combinations, insufficient BARs/DMA mask failures, too many VFs, PF/VF command channel mismatch, and MSI-X disabled/fallback paths.
