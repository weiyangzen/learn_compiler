# Research: sources/linux/include/linux/platform_data/cros_ec_proto.h

## Purpose
This header defines the Linux-side ChromeOS EC transport and device abstraction. It bridges bus-specific EC drivers, MFD/platform child devices, and host-command users through a common `cros_ec_device`, `cros_ec_command`, and helper API.

## Important APIs/data structures
- `struct cros_ec_command` is the generic command envelope with version, command ID, output/input sizes, EC result, and flexible data buffer.
- `struct cros_ec_device` stores transport limits, buffers, locking, transfer callbacks (`cmd_xfer`, `pkt_xfer`), direct memory-read support, wake/suspend state, MKBP event data, host-event wake mask, platform children, and panic/event notifier heads.
- `struct cros_ec_platform` passes an EC name and command offset for child devices behind another EC interface.
- `struct cros_ec_dev` is the class/sysfs-facing device wrapper and caches feature data from `EC_CMD_GET_FEATURES`.
- Public helpers include `cros_ec_prepare_tx`, `cros_ec_check_result`, `cros_ec_cmd_xfer`, `cros_ec_cmd_xfer_status`, `cros_ec_query_all`, `cros_ec_get_next_event`, `cros_ec_get_host_event`, `cros_ec_check_features`, `cros_ec_get_sensor_count`, `cros_ec_cmd`, `cros_ec_cmd_readmem`, and `cros_ec_get_cmd_versions`.

## Control flow
A bus driver fills `struct cros_ec_device`, initializes limits/buffers/callbacks, and registers the EC. Client drivers create `struct cros_ec_command` requests and call the helper transfer functions. The transport serializes transactions with `ec_dev->lock`, sends through `cmd_xfer` or `pkt_xfer`, records the EC result separately from communication failure, and dispatches MKBP or panic events through notifier chains.

## Dependencies
The header includes device, mutex, notifier, lockdep, and `cros_ec_commands.h` definitions. It depends on protocol constants for max overhead and event payload layout, and on platform-device/class types for MFD child integration.

## Integration points
- Physical transports such as LPC, I2C, SPI, or ISH populate callbacks and buffer sizes.
- EC child drivers use `struct cros_ec_dev` and `cros_ec_cmd()` to issue host commands without knowing the bus.
- MKBP, sensorhub, wake, panic, PD, and debugfs paths consume event metadata and notifier hooks exposed here.

## Risks
Incorrect `max_request`, `max_response`, or overhead accounting can corrupt command buffers. Callers must distinguish a negative transfer error from a successful transfer with non-success `msg.result`. Command offsets for passthrough devices are easy to mishandle, and suspend/wake fields must stay consistent with notifier and host-sleep command behavior.

## Test/build signals
Compilation verifies struct visibility for EC child drivers and transport drivers. Runtime smoke signals include successful protocol query, command-version discovery, feature caching, host-event retrieval, and correct notifier delivery after an EC interrupt. Suspend/resume tests should confirm host wake masks and `last_resume_result` accounting.
