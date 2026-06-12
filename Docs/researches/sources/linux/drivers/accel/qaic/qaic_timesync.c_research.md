# Research: sources/linux/drivers/accel/qaic/qaic_timesync.c

## Purpose
Implements two QAIC time-synchronization helpers over MHI: a periodic host-to-device UTC offset publisher and a boot-time request/ack exchange used while firmware is still initializing.

## Important APIs/Data Structures
`struct qts_hdr`, `struct qts_timeval`, and `struct qts_host_time_sync_msg_data` define the protocol. `struct mqts_dev` stores periodic-sync channel state, including the timer, qtimer MMIO address, and reusable transmit buffer. Public entry points are `qaic_timesync_init()`, `qaic_timesync_deinit()`, and `qaic_mqts_ch_stop_timer()`.

## Control Flow
The periodic channel probe allocates `mqts_dev`, prepares MHI, maps the device qtimer register through `qdev->bar_mhi`, and starts a timer. Each timer tick reads host real time and device qtimer, computes the microsecond offset, fills the transmit message, and queues it to `QAIC_TIMESYNC_PERIODIC`. The boot channel probe prepares `QAIC_TIMESYNC`, posts one receive buffer, and `qaic_boot_timesync_worker()` answers `QAIC_TS_CMD_TO_HOST` requests with current wall-clock time or logs ACKs from the device.

## Dependencies
Uses timers, MHI, MMIO reads, real-time clock helpers, arithmetic conversion helpers, workqueues, and the QAIC root device’s workqueue/channel pointers.

## Integration Points
Registered from `qaic_drv.c` during module init. Suspend logic in `qaic_drv.c` explicitly stops the periodic timer via `qaic_mqts_ch_stop_timer()` before forcing reset/power-down.

## Risks
The periodic path assumes the qtimer register is readable and that a simple host-minus-device offset is sufficient. If MHI returns repeated `-EAGAIN`, the timer keeps retrying. Boot-time responses are requeued before processing to avoid races, so error handling must not leak response objects.

## Test/Build Signals
Module parameter `timesync_delay_ms` controls the periodic cadence. Runtime signals are successful MHI registration for both channels, timer activity, and debug logs showing ACKs or invalid message types.
