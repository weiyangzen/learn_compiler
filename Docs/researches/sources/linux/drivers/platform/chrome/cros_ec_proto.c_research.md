# Research: sources/linux/drivers/platform/chrome/cros_ec_proto.c

## Purpose

This file is the shared ChromeOS Embedded Controller protocol helper layer. It formats EC host commands for legacy and packet protocols, discovers protocol capabilities, serializes command transfer through the EC lock, maps EC result codes to Linux errors, fetches MKBP events, and provides convenience helpers for features, sensors, memory-map reads, and generic command execution.

## Important APIs/Data Structures

- `cros_ec_prepare_tx()` formats `struct cros_ec_command` into `ec_dev->dout`, choosing `struct ec_host_request` packet framing for protocol v3+ or legacy proto2 bytes.
- `cros_ec_cmd_xfer()` is the locked low-level command entry point; `cros_ec_cmd_xfer_status()` additionally maps `msg->result` into Linux errno values.
- `cros_ec_query_all()` probes protocol v3 via `EC_CMD_GET_PROTOCOL_INFO`, falls back to legacy `EC_CMD_HELLO`, allocates `din`/`dout`, probes MKBP and host sleep support, and fills wake-event masks.
- `cros_ec_get_next_event()` and `cros_ec_get_host_event()` consume EC MKBP or legacy keyboard events into `ec_dev->event_data`.
- `cros_ec_check_features()`, `cros_ec_get_sensor_count()`, `cros_ec_cmd()`, `cros_ec_cmd_readmem()`, and `cros_ec_get_cmd_versions()` are exported helpers for other Chrome EC subdrivers.
- `cros_ec_error_map[]` is the central EC-result-to-errno translation table.

## Control Flow

- Outbound transfer starts with public callers building a `struct cros_ec_command`, then entering `cros_ec_cmd_xfer()` or `cros_ec_cmd_xfer_status()`.
- If the protocol is unknown, `cros_ec_cmd_xfer()` calls `cros_ec_query_all()` before sending. It clamps `insize`, rejects oversized direct or passthrough requests, and then calls `cros_ec_send_command()`.
- `cros_ec_send_command()` delegates to `cros_ec_xfer_command()`, which picks `pkt_xfer` for protocol v3+ and `cmd_xfer` for older protocols, surrounding the transport call with tracepoints.
- Commands returning `EC_RES_IN_PROGRESS` are followed by `cros_ec_wait_until_complete()`, which polls `EC_CMD_GET_COMMS_STATUS` up to `EC_COMMAND_RETRIES`.
- Event handling chooses legacy `EC_CMD_MKBP_STATE` when MKBP is absent, otherwise requests the highest supported `EC_CMD_GET_NEXT_EVENT` version up to v3 and updates cached event data and wake classification.
- Feature and sensor helpers lazily query EC state using `EC_CMD_GET_FEATURES`, `EC_CMD_MOTION_SENSE_CMD`, or the LPC memory-map fallback.

## Dependencies

- EC command ABI definitions from `<linux/platform_data/cros_ec_commands.h>` and device structures from `<linux/platform_data/cros_ec_proto.h>`.
- Transport callbacks supplied by bus drivers through `ec_dev->cmd_xfer`, `ec_dev->pkt_xfer`, and optional `cmd_readmem`.
- Kernel allocation, mutex, delay, unaligned access, and device-managed allocation helpers.
- Tracepoints declared in `cros_ec_trace.h`.

## Integration Points

- SPI, rpmsg, LPC, I2C, UART, and other EC transports call `cros_ec_prepare_tx()` and plug their xfer callbacks into this layer.
- Chrome EC child drivers use exported helpers for sysfs, Type-C, sensorhub, feature discovery, and command version probing.
- The notifier/event pipeline depends on `ec_dev->event_data`, `event_size`, `last_event_time`, and host-event wake filtering.
- `cros_ec_query_all()` mutates `ec_dev` buffer sizes and protocol fields, so transport registration must provide enough initial state for probing.

## Risks

- Protocol negotiation is stateful: bad fallback behavior can leave `proto_version`, `pkt_xfer`, or buffer sizes inconsistent for all later commands.
- Return semantics are subtle: raw transfer success can still carry EC command failure in `msg->result`; callers need `cros_ec_cmd_xfer_status()` when errno mapping is desired.
- `EC_RES_IN_PROGRESS` polling depends on retry timing and response lengths; a zero-length success response is treated as protocol error.
- Wake-event filtering has policy impact during suspend; default masks are used when older EC firmware lacks the wake-mask command.
- Passthrough command sizing differs from direct EC sizing and can reject valid-looking commands when PD passthrough is unavailable.

## Test/Build Signals

- Built as the ChromeOS EC protocol helper module with many `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL` users.
- `cros_ec_proto_test.c` exercises formatting, protocol discovery, transfer bounds, in-progress polling, event parsing, feature caching, sensor counts, and command wrappers.
- Runtime signals include `cros_ec_request_start` and `cros_ec_request_done` trace events plus device debug logs for protocol version, MKBP support, and wake-mask fallback.
