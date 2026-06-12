# Research: sources/linux/drivers/platform/chrome/cros_ec_trace.h

## Purpose

This header declares trace events for ChromeOS EC command transfer start and completion. It records command version, passthrough offset, base command ID, request/response sizes, EC result, and transport return value for protocol-level observability.

## Important APIs/Data Structures

- `TRACE_EVENT(cros_ec_request_start)` captures `version`, EC passthrough `offset`, base `command`, `outsize`, and `insize` from `struct cros_ec_command`.
- `TRACE_EVENT(cros_ec_request_done)` captures the same fields plus `result` and transfer `retval`.
- Command offsets are computed with `EC_CMD_PASSTHRU_OFFSET(CROS_EC_DEV_PD_INDEX)` so passthrough commands can be displayed as an offset plus base command.
- `EC_CMDS` and `EC_RESULT` symbolic tables are supplied by `cros_ec_trace.c`.

## Control Flow

- The header is included normally by users that need tracepoint prototypes.
- `cros_ec_trace.c` includes it with `CREATE_TRACE_POINTS` to generate definitions.
- `cros_ec_proto.c` emits the start event immediately before calling a transport xfer callback and emits the done event immediately after it returns.

## Dependencies

- Linux tracepoint infrastructure.
- Chrome EC command and protocol definitions for `struct cros_ec_command` and command constants.
- The generated trace include path/file declarations at the end of the header.

## Integration Points

- Shared by all Chrome EC transports because tracing is done in the common protocol layer.
- Tracefs/ftrace users can monitor EC command latency, result codes, and passthrough routing without modifying transport drivers.
- Symbolic printing relies on `cros_ec_trace.c` being compiled with matching macro tables.

## Risks

- The done trace uses `%u` for `retval` despite storing an `int`, so negative return values may print as unsigned values.
- The event field names and formats are trace ABI for debugging tools.
- Passthrough offset math assumes the command numbering scheme used by Chrome EC headers.

## Test/Build Signals

- Build success with `cros_ec_trace.c` verifies trace event generation.
- Runtime signal is the availability of `cros_ec_request_start` and `cros_ec_request_done` trace events and their emission around every common EC command xfer.
