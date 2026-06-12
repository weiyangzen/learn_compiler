# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_heartbeat.c

## Purpose
Implements device heartbeat allocation, configuration, liveness polling, firmware timer programming, and fatal-error escalation when admin heartbeat counters stop progressing.

## Important APIs/Data Structures
Key exported entry points are `adf_heartbeat_init`, `adf_heartbeat_start`, `adf_heartbeat_shutdown`, `adf_heartbeat_check_ctrs`, `adf_heartbeat_ms_to_ticks`, `adf_heartbeat_save_cfg_param`, and `adf_heartbeat_status`.

## Control Flow
Init allocates a small coherent DMA page and heartbeat state. Start optionally patches the expected counter count, reads/configures the heartbeat interval, converts milliseconds to device ticks, and sends the admin command. Status checks rate-limit polling, snapshots DMA heartbeat counters, compares current vs previous per-AE/per-thread responses through `check_ae`, increments failure streaks, and marks the device unresponsive after `ADF_CFG_HB_COUNT_THRESHOLD` stagnant polls. Repeated faults trigger `adf_notify_fatal_error` through a reset backoff window. Shutdown frees coherent memory and state.

## Dependencies
Uses admin messaging (`adf_send_admin_hb_timer`, `adf_notify_fatal_error`), config store helpers, device clock helpers, DMA allocation, and transport/hardware metadata such as `num_hb_ctrs`, `ae_mask`, and `get_hb_clock`.

## Integration Points
Lifecycle is driven from `adf_init.c`; debugfs readers and error-injection helpers call into this file; some platforms override counter-shape validation through `hw_device->check_hb_ctrs`.

## Risks
Heartbeat logic is concurrency-sensitive and firmware-shape-sensitive. Mis-sizing counters, polling too frequently, or mishandling firmware variants can produce false negatives or false positives that unnecessarily reset the device.

## Test/Build Signals
Build signals include coherent DMA allocation and exported symbols. Runtime signals are heartbeat debugfs reads, config persistence of the timer value, and fatal-error notifications when counters stall.
