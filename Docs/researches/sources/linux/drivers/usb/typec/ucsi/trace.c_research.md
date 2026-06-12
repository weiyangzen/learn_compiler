# Research: sources/linux/drivers/usb/typec/ucsi/trace.c

## Purpose
This file instantiates UCSI tracepoints and supplies string conversion helpers for UCSI command and recipient IDs. It is the trace definition unit for the `ucsi` trace system.

## Important APIs and Data Structures
The file defines `CREATE_TRACE_POINTS`, includes `ucsi.h` and `trace.h`, and provides two lookup tables: `ucsi_cmd_strs[]` for UCSI command names and `ucsi_recipient_strs[]` for alternate-mode recipients. The exported-to-trace helpers are `ucsi_cmd_str(u64 raw_cmd)` and `ucsi_recipient_str(u8 recipient)`.

## Control Flow
Tracepoint instantiation happens at compile time through `trace.h`. At runtime, trace formatting calls `ucsi_cmd_str()` to mask the low command byte and return a known command string or "Unknown command" for out-of-range values. `ucsi_recipient_str()` indexes the recipient string array directly.

## Dependencies
It depends on UCSI command and recipient constants from `ucsi.h` and the event declarations in local `trace.h`. It is included in the build only when tracing is enabled for `typec_ucsi`.

## Integration Points
`ucsi.c` emits `trace_ucsi_run_command()`, `trace_ucsi_reset_ppm()`, `trace_ucsi_connector_change()`, `trace_ucsi_register_port()`, and `trace_ucsi_register_altmode()` through declarations in `trace.h`. This file backs those tracepoint symbols and their command/recipient string formatting.

## Risks
`ucsi_recipient_str()` does not bounds-check recipient values, so trace callers must pass valid UCSI recipient constants. Command string coverage must track newly added UCSI opcodes to avoid unhelpful "Unknown command" output.

## Test and Build Signals
Build signals include successful tracing builds with no undefined tracepoint symbols. Runtime signals are readable `ucsi:*` trace events with command names, command return status, connector status summaries, and altmode recipient labels.
