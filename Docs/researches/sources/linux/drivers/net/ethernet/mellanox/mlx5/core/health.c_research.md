# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/health.c

## Purpose
`health.c` monitors mlx5 firmware/device health, detects fatal sensors and missed health-counter updates, reports firmware and fatal errors through devlink health reporters, and drives recovery or unload flows.

## Important APIs/Data Structures
Public helpers include `mlx5_get_nic_state()`, `mlx5_set_nic_state()`, `mlx5_health_check_fatal_sensors()`, `mlx5_enter_error_state()`, `mlx5_error_sw_reset()`, `mlx5_health_wait_pci_up()`, `mlx5_fw_reporters_create()`, `mlx5_trigger_health_work()`, `mlx5_start_health_poll()`, `mlx5_stop_health_poll()`, `mlx5_start_health_fw_log_up()`, `mlx5_drain_health_wq()`, `mlx5_health_init()`, and `mlx5_health_cleanup()`.

Fatal sensor codes cover PCI communication failure, PCI channel error, NIC disabled, NIC software reset, and firmware reset-request syndrome. `struct mlx5_fw_reporter_ctx` packages syndrome and miss-counter data for devlink reports.

## Control Flow
Health polling is timer-based. `poll_health()` ignores devices already in internal error, checks fatal sensors, prints health buffer details, marks internal error, and queues fatal work on first fatal error. If no fatal sensor is present, it checks the firmware health counter for repeated misses and queues non-fatal report work after `MAX_MISSES`. It also reports new health syndromes.

Fatal work enters error state, then either reports to devlink health, attempts recovery through the reporter, or directly calls recovery when no reporter exists. Recovery disables the bad device, waits for PCI reads to return, calls `mlx5_recover_device()`, and rechecks sensors. Software reset recovery can use a VSC semaphore to coordinate reset among PFs and write NIC interface state to request firmware reset.

Initialization creates devlink reporters, a vNIC reporter, a single-thread health workqueue, and report work items. Cleanup cancels timestamp work, destroys the workqueue, and destroys reporters.

## Dependencies
The file depends on mlx5 initial-segment health buffers, PCI state, VSC semaphore helpers, firmware tracer dump helpers, devlink health reporters, vNIC reporter code, timeout values, and driver load/recovery helpers.

## Integration Points
Firmware reset code stops/starts health polling around sync reset. Core driver initialization and teardown call health lifecycle functions. Devlink health infrastructure consumes diagnose, dump, and recover callbacks. Other code uses NIC state getters/setters during teardown and reset.

## Risks
Health work and device teardown are coordinated by `MLX5_DROP_HEALTH_WORK`; missing it can run recovery while resources are being removed. Entering error state flushes commands and notifies events, so false positives are disruptive. PCI reads returning `0xffffffff` are treated as unavailable PCI, not ordinary firmware syndrome.

## Test/Build Signals
Runtime signals include fatal error logs, health buffer dumps, devlink reporter creation warnings, recovery success/failure messages, and "health works are not permitted" during teardown. Build signals involve devlink reporter callback signatures and health buffer IFC fields.
