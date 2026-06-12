# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.c

## Purpose
This file manages auxiliary devices that represent active mlx5 subfunctions. It listens to VHCA state changes, creates/removes `mlx5_sf_dev` auxiliary devices, probes already-active externally created SFs, and tracks devices by SF index.

## Important APIs/Data Structures
External APIs are `mlx5_sf_dev_allocated()`, `mlx5_sf_dev_notifier_init()`, `mlx5_sf_dev_table_create()`, `mlx5_sf_dev_notifier_cleanup()`, and `mlx5_sf_dev_table_destroy()`. `struct mlx5_sf_dev_table` stores an xarray of devices, SF BAR base/length, optional active-probe workqueue, stop flag, and parent device. `struct mlx5_sf_dev_active_work_ctx` carries queried active-state information into VHCA per-index workqueues. Sysfs exposes read-only `sfnum` for each auxiliary device.

## Control Flow
Table creation checks SF and VHCA-event support, calculates SF BAR length from capability, initializes the devices xarray, optionally starts a workqueue that queries all active SFs for non-local management, and arms every local SF function for VHCA events. VHCA events are filtered to the SF function-ID range. Active events add an auxiliary device if missing; allocated/invalid/teardown states delete existing devices. Destroy stops active work, removes every auxiliary device, warns if the xarray is not empty, and frees the table.

## Dependencies
The file depends on auxiliary bus APIs, VHCA event registration and workqueues, SF capability helpers, PCI BAR resource information, mlx5 auxiliary-device index allocation, tracepoints, xarrays, and sysfs attribute groups.

## Integration Points
`sf/dev/driver.c` binds to the created auxiliary devices and probes them into child mlx5 core devices. `sf/vhca_event.c` supplies the state-change notifier and workqueue fanout. Devlink SF activation eventually triggers the active VHCA state that causes device creation.

## Risks
State changes can race with external controller actions; the code explicitly accepts a window where a queried-active SF may become inactive before probe completes. Xarray insertion happens after auxiliary device add, so unwind must delete/uninit the device if insertion fails. BAR offset calculation depends on SF index and firmware-reported size.

## Test/Build Signals
Build requires `CONFIG_MLX5_SF`. Runtime checks should cover active-state add, teardown delete, externally active SF discovery, sysfs `sfnum`, workqueue stop during teardown, and xarray empty warnings.
