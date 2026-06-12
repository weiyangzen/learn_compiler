# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/main.c

## Purpose
This is the central mlx5 core PCI driver entry point. It owns module parameters, PCI probe/remove, HCA firmware enable/open/teardown, one-time software object setup, runtime load/unload, devlink registration, error recovery, suspend/resume, shutdown, and core-device allocation/lifetime.

## Important APIs/Data Structures
Externally visible functions include capability queries (`mlx5_core_get_caps`, `mlx5_core_get_caps_mode`, `mlx5_is_roce_on`), HCA commands (`mlx5_core_enable_hca`, `mlx5_core_disable_hca`), lifecycle functions (`mlx5_mdev_init`, `mlx5_mdev_uninit`, `mlx5_init_one`, `mlx5_uninit_one`, `mlx5_load_one`, `mlx5_unload_one`, light init variants), recovery helpers (`mlx5_disable_device`, `mlx5_recover_device`), VF PF-driver accessors, and event replay helpers.

Important state includes module parameters `debug_mask` and `prof_sel`, the global `sw_owner_id`, the `sw_vhca_ida`, HCA capability storage, `profile[]`, `mlx5_core_driver`, and `mlx5_core_pci_table`.

## Control Flow
Module init validates parameters, initializes debugfs, initializes Ethernet support, registers the SF driver, and registers the PCI driver. Probe allocates devlink/core-device memory, sets PF/VF type, allocates an auxiliary-device index, initializes core software state, initializes PCI/BAR/MMIO/VSC, initializes shared devlink state, and calls full device initialization.

`mlx5_mdev_init` initializes mutexes, debugfs, command software state, timeouts, health, page allocation, auxiliary devices, HCA capability buffers, notifier chains, and a software VHCA id. `mlx5_pci_init` enables the PCI device, requests BARs, sets bus mastering and DMA masks, maps the initialization segment, initializes VSC discovery, and enables PTM.

Full initialization uses `mlx5_function_setup` to wait for firmware, enable the command interface and HCA, start health polling, set ISSI, allocate startup pages, set HCA control/caps, initialize the HCA, set driver version, and query final caps. It then performs one-time software setup (`mlx5_init_once`), registers devlink params, loads runtime subsystems (`mlx5_load`), marks the interface up, registers auxiliary devices, and enables crash dump/hwmon services.

Runtime load allocates BFREGs, starts events and page allocation, creates IRQ/EQ tables, loads clock/tracer/reset/hypervisor/resource-dump/fpga/flow-steering/EC/SR-IOV/SF/devlink trap subsystems. Unload reverses this order. Uninit unregisters users, clears interface-up state, unloads, unregisters devlink params, cleans one-time software state, and tears down firmware. Error recovery unloads on PCI error, reenables PCI on slot reset, waits for health counter activity, and reloads in resume/recovery.

## Dependencies
The file depends on most mlx5 subsystems: command interface, health, page allocation, IRQ/EQ, flow steering, MPFS, eswitch, devlink, firmware reset, clock, VXLAN/Geneve, devcom, PCI VSC, tracer, ECPF, HV VHCA, resource dump, SF, IRQ allocation, hwmon, lag, shared devlink, and Linux PCI/devlink/module/DMA APIs.

## Integration Points
It binds mlx5 devices through the PCI table and publishes the core device to auxiliary drivers. Devlink registration and params are coordinated here. Subsystems initialized here consume the capabilities queried and set by this file. Recovery, suspend/resume, shutdown, SR-IOV configuration, and VF PF-driver access all enter through this driver object.

## Risks
Lifecycle ordering is critical: many subsystems depend on command interface, IRQs, EQs, health, page allocation, and flow steering being initialized in the correct sequence and unwound in reverse. Firmware wait paths must exit promptly when removal sets `MLX5_BREAK_FW_WAIT`. Capability setting writes firmware state and must respect max/current caps and devlink parameters. Probe failure, load failure, and PCI error paths are large and can leak resources or leave firmware enabled if new steps are inserted without matching unwind. Fast shutdown intentionally enters error state and skips much software cleanup after firmware teardown.

## Test/Build Signals
Build coverage spans many Kconfig combinations: Ethernet enabled/disabled, SF, ECPF, PCIe TPH, VXLAN, devlink, and PF/VF. Runtime tests should cover normal probe/remove, reload through devlink, light init/uninit, suspend/resume, PCI AER recovery, shutdown, invalid `prof_sel`, RoCE devlink parameter influence, capability query/set failures, and fault injection at each init/load step to validate unwind.
