# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/devlink.c

## Purpose
This file implements devlink control for mlx5 subfunction ports. It creates and deletes SF devlink ports, transitions SF function state between active and inactive, maps firmware VHCA state to devlink state/opstate, and keeps devlink SF state synchronized with firmware and peer-device events.

## Important APIs/Data Structures
Public APIs include `mlx5_devlink_sf_port_new()`, `mlx5_devlink_sf_port_del()`, `mlx5_devlink_sf_port_fn_state_get()`, `mlx5_devlink_sf_port_fn_state_set()`, `mlx5_sf_notifiers_init()`, `mlx5_sf_table_init()`, `mlx5_sf_notifiers_cleanup()`, `mlx5_sf_table_cleanup()`, and `mlx5_sf_table_empty()`. `struct mlx5_sf` stores devlink port wrapper, port index, controller, software ID, hardware function ID, and hardware state. `struct mlx5_sf_table` stores the parent device, function-ID xarray, and state mutex.

## Control Flow
New-port validation enforces PCI-SF flavour, driver-assigned port index, required user SF number, controller constraints, PF number match, switchdev mode, and hardware-table support. Allocation reserves an SF hardware ID, converts software to hardware function ID, inserts into the function-ID xarray, and loads the eswitch SF vport. State set locks the table and calls enable-HCA or disable-HCA wrappers, updating local state to active or teardown-request. Delete unloads the eswitch vport and either frees immediately or defers hardware ID recycling until firmware reports allocated state. Notifiers delete all SFs on legacy-mode switch, update state from VHCA events, and attach peer devlink to the devlink port.

## Dependencies
The file depends on devlink port APIs, mlx5 eswitch loading/unloading, SF hardware-table APIs, SF firmware command wrappers, VHCA event notifiers, mlx5 blocking notifier chains, ECPF/controller helpers, tracepoints, xarrays, and mutexes.

## Integration Points
User space reaches this code through devlink port creation/deletion and port function state operations. `sf/hw_table.c` supplies hardware ID allocation and deferred recycling. `sf/dev/dev.c` and `sf/dev/driver.c` create child devices after activation and publish peer devlink state back through the notifier.

## Risks
The state machine is distributed across user commands, firmware VHCA events, eswitch vport load/unload, and auxiliary device probe. Incorrect locking or event filtering can leave an SF active but detached, or free an ID still in use. Devlink deletion of active SFs intentionally defers recycling, so missing VHCA events require destroy-time cleanup.

## Test/Build Signals
Runtime tests should cover devlink SF add/delete, duplicate `sfnum`, invalid controller/PF/flavour inputs, switchdev gating, activate/deactivate transitions, VHCA active/in-use/allocated event updates, peer devlink association, and cleanup when switching eswitch mode to legacy.
