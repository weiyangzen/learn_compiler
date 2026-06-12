# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_init.c

## Purpose
Owns the high-level QAT device lifecycle: service registration, bring-up, start, stop, shutdown, restart, and cross-service event notification.

## Important APIs/Data Structures
Exports `adf_service_register`, `adf_service_unregister`, `adf_dev_up`, `adf_dev_down`, `adf_dev_restart`, plus notifier helpers for restarting/restarted/fatal-error events.

## Control Flow
The file maintains a global service list protected by `service_lock`. `adf_dev_init` validates configuration, initializes transport, admin comms, arbiter, AE state, firmware, IRQs, PF/VF comms, heartbeat, rate limiting, telemetry, and then sends `ADF_EVENT_INIT` to registered services. `adf_dev_start` starts AEs, sends admin init, measures clocks, enables PM/timer/heartbeat/RL/TL, starts services, registers crypto/compression algorithms, and adds debugfs/sysfs. `adf_dev_stop` performs the reverse ordering for live services and runtime resources, while `adf_dev_shutdown` tears down firmware, IRQs, config, telemetry, heartbeat, RL, arbiter, and transport. `adf_dev_up/down/restart` wrap those flows under `state_lock`.

## Dependencies
Depends on virtually every common subsystem: transport, AEs, firmware loader, admin comms, ISR, debugfs, sysfs, RL, heartbeat, telemetry, crypto/compression algorithm registration, and hardware-specific callback vectors.

## Integration Points
This is the main orchestration hub used by PCI probe/remove, sysfs state control, and SR-IOV enable/disable flows.

## Risks
Ordering mistakes here can leak resources, notify services too early, or leave stale status bits set. Error unwinding is spread across many callbacks and requires the status bitmap to stay accurate.

## Test/Build Signals
Device state bits, successful algorithm registration, debugfs/sysfs presence, and restart behavior are the strongest runtime signals. Build signal is successful link resolution across all common subsystems.
