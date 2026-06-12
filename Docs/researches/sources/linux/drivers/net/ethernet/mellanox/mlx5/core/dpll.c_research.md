# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/dpll.c

## Purpose
Implements the mlx5 auxiliary DPLL driver for SyncE-capable devices, exposing clock lock status, quality level, pin state, and frequency offset through the Linux DPLL subsystem.

## Important APIs/Data Structures
- `struct mlx5_dpll` stores DPLL device/pin handles, trackers, workqueue, last-notified status, mlx5 device, notifier, and tracked netdev.
- `mlx5_dpll_device_ops` and `mlx5_dpll_pins_ops` provide DPLL callbacks.
- `mlx5_dpll_synce_status_get()` / `_set()` read and write SyncE status via `MLX5_REG_MSEES`.
- Auxiliary driver `mlx5_dpll_driver` binds to `MLX5_ADEV_NAME ".dpll"`.

## Control Flow
Probe sets SyncE free-running, reads clock identity, gets/registers a shared DPLL device and pin, starts netdev tracking, and queues periodic polling. The delayed worker reads firmware SyncE status every 500 ms and sends DPLL or pin notifications on changes. Remove cancels work, unregisters netdev tracking, releases DPLL objects, frees state, and returns firmware to free-running.

## Dependencies
Depends on Linux DPLL APIs, mlx5 register access, auxiliary bus, mlx5 blocking notifier events, and SyncE firmware registers.

## Integration Points
`dev.c` creates the `.dpll` auxiliary device when SyncE registers are supported. Netdev uplink events associate the DPLL pin with the active Ethernet netdev.

## Risks
Probe has many staged registrations, so unwind order must remain exact. Periodic polling can miss transient states between intervals. Firmware quality-level interpretation currently requires network option 1 and rejects unknown SSM/enhanced SSM combinations.

## Test/Build Signals
Build with `CONFIG_MLX5_DPLL` and DPLL subsystem support. Runtime signals include DPLL device/pin visibility, lock state notifications, netdev pin association, and clean auxiliary remove.
