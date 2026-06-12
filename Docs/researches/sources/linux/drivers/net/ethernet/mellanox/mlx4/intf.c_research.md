# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/intf.c

## Purpose

`intf.c` manages mlx4 auxiliary devices and event-notifier integration. It exposes Ethernet and IB child devices through the Linux auxiliary bus, starts/stops those child interfaces as the mlx4 device state changes, restarts bonding-capable auxiliary devices when HA/bonded mode changes, and provides device event notifier registration.

## Important APIs/Data Structures

- `mlx4_adev_init()` and `mlx4_adev_cleanup()` allocate/free per-device auxiliary-device storage and a stable auxiliary-device ID from `mlx4_adev_ida`.
- `add_adev()` and `del_adev()` create and destroy `struct mlx4_adev` wrappers around `struct auxiliary_device`.
- `mlx4_register_auxiliary_driver()` and `mlx4_unregister_auxiliary_driver()` wrap auxiliary bus driver registration for mlx4 protocol drivers.
- `mlx4_register_device()` and `mlx4_unregister_device()` set/clear `MLX4_INTERFACE_STATE_UP`, rescan child devices, and start/stop catastrophic-error polling.
- `mlx4_do_bond()` enables/disables bonded mode and restarts interested auxiliary drivers.
- `mlx4_dispatch_event()`, `mlx4_register_event_notifier()`, and `mlx4_unregister_event_notifier()` provide an atomic notifier chain for mlx4 device events.
- `mlx4_get_devlink_port()` returns the devlink port object for a physical port.

## Control Flow

Auxiliary initialization allocates a unique ID and an array of auxiliary-device pointers, one for each supported protocol descriptor. `add_drivers()` scans protocol descriptors, checks support with `is_eth_supported()` or `is_ib_supported()`, and adds missing auxiliary devices. `delete_drivers()` removes unsupported devices or all devices when the interface is not up. `rescan_drivers_locked()` performs delete then conditional add under `intf_mutex`.

Device registration locks `intf_mutex`, marks the interface up, rescans drivers, unlocks, rolls back on errors by unregistering, and starts catastrophic polling. Unregistration stops polling, handles VF deletion error-state detection, clears interface-up state under the mutex, and rescans to delete children.

Bonding toggles first verifies port-remap support, updates firmware RX port checking and virtual-to-physical port mapping as needed, toggles `MLX4_FLAG_BONDED`, then walks active auxiliary devices. For loaded drivers that advertise `MLX4_INTFF_BONDING` and are not blocked by SR-IOV multifunction mode, it deletes and re-adds the auxiliary device to restart the protocol driver with the new bonded-mode state.

Event dispatch simply calls the device's atomic notifier chain. Auxiliary device release frees the wrapper and clears the corresponding pointer in `priv->adev`.

## Dependencies

This file depends on Linux auxiliary bus, device core, IDA, mutex, notifier chains, allocation helpers, devlink, and error codes. It depends on mlx4 core state in `struct mlx4_priv`, `struct mlx4_dev`, `dev->caps`, `dev->persist`, bonding flags, firmware config helpers from `fw.c`, and catastrophic polling helpers.

## Integration Points

- Ethernet and IB mlx4 protocol drivers register as auxiliary drivers through the exported registration helpers.
- `eq.c` and firmware/event paths dispatch link, port-management, and error events through the notifier chain initialized in core private state.
- Bonding mode changes call firmware helpers `mlx4_disable_rx_port_check()` and `mlx4_virt2phy_port_map()`.
- Devlink users can retrieve per-port devlink objects through `mlx4_get_devlink_port()`.

## Risks

- Auxiliary device lifetime relies on `adev_release()` clearing `priv->adev[idx]`; double delete or stale pointer use would corrupt child-device state.
- `intf_mutex` protects rescans and bonding restarts; callers must avoid holding conflicting device locks that could deadlock with auxiliary probe/remove.
- Bonding restarts delete and recreate auxiliary devices while preserving only protocol support state; driver reload errors leave that protocol absent.
- SR-IOV multifunction mode disables HA restart for bonding-capable interfaces, so behavior differs between PF-only and SR-IOV configurations.
- VF removal checks the communication channel and may force persistent error state if the channel is already down.

## Test/Build Signals

Build coverage should include auxiliary bus support, mlx4 Ethernet and IB auxiliary drivers, devlink, and SR-IOV configurations. Runtime signals include successful creation/removal of `mlx4.eth` and/or `mlx4.ib` auxiliary devices based on port types, clean register/unregister cycles, notifier callbacks for port events, bonding enable/disable with expected auxiliary driver restart, rollback when child add fails, and no device lifetime warnings during module unload or PCI remove.
