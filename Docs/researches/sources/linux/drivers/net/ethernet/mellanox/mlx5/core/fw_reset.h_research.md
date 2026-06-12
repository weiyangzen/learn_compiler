# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.h

## Purpose
`fw_reset.h` declares the mlx5 firmware reset control API used by core driver, devlink reload, health, and teardown paths.

## Important APIs/Data Structures
The header exposes reset query and trigger helpers (`mlx5_fw_reset_query()`, `mlx5_fw_reset_set_reset_sync()`, `mlx5_fw_reset_set_live_patch()`), state helpers (`mlx5_fw_reset_in_progress()`, `mlx5_fw_reset_verify_fw_complete()`), completion and unload helpers (`mlx5_fw_reset_wait_reset_done()`, `mlx5_sync_reset_unload_flow()`), event lifecycle (`mlx5_fw_reset_events_start()`, `mlx5_fw_reset_events_stop()`, `mlx5_drain_fw_reset()`), and module lifecycle (`mlx5_fw_reset_init()`, `mlx5_fw_reset_cleanup()`).

## Control Flow
Callers initialize reset support, start EQ event handling when the device is ready, trigger/query reset operations through the public functions, wait for completion during devlink reload, drain work during teardown, stop events, and clean up the reset state.

## Dependencies
The header includes `mlx5_core.h`, so it depends on `struct mlx5_core_dev` and related devlink/netlink types made visible by the core driver includes.

## Integration Points
Implemented by `fw_reset.c`, this API is used by firmware activation, driver unload/reload, health recovery coordination, and event setup/teardown.

## Risks
The API exposes asynchronous state; users must pair event start/stop and call drain before freeing driver state. Waiting for reset completion only makes sense after `mlx5_fw_reset_set_reset_sync()` has marked a pending completion.

## Test/Build Signals
Compile failures indicate signature drift between users and `fw_reset.c`. Runtime validation is through reset event logs and devlink reset behavior.
