# Research: sources/linux/drivers/usb/typec/ucsi/trace.h

## Purpose
This header declares trace events for the UCSI core. The events expose command execution, PPM reset, connector status changes, port registration, and alternate-mode registration to Linux tracing.

## Important APIs and Data Structures
The header defines `TRACE_SYSTEM ucsi`, declares helper prototypes `ucsi_cmd_str()` and `ucsi_recipient_str()`, and declares three event classes: `ucsi_log_command`, `ucsi_log_connector_status`, and `ucsi_log_register_altmode`.

Concrete events are `ucsi_run_command`, `ucsi_reset_ppm`, `ucsi_connector_change`, `ucsi_register_port`, and `ucsi_register_altmode`. Connector status events capture connector number, change bits, power opmode, connection state, power direction, partner flags/type, RDO, and BC status.

## Control Flow
There is no independent runtime control flow. When `ucsi.c` calls generated trace functions, the tracepoint machinery copies fields from the command or connector into trace entries and prints them with `TP_printk()`.

## Dependencies
It depends on Linux tracepoint support, Type-C altmode structures, UCSI bitfield macros, and `struct ucsi_connector` from `ucsi.h`. The bottom include section sets `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace`, requiring `trace.c` to instantiate definitions.

## Integration Points
The header is included by UCSI core code for trace call prototypes and by `trace.c` for tracepoint definitions. Its connector status field extraction uses `UCSI_CONSTAT()` so trace output follows version-aware bitfield interpretation.

## Risks
Trace events dereference `struct ucsi_connector` and `struct typec_altmode`, so callers must ensure these objects are alive while tracing. Recipient string conversion is handled outside this header and assumes valid indices. Adding new connector fields requires matching version-aware macros in `ucsi.h`.

## Test and Build Signals
Build signals are successful compilation with `CONFIG_TRACING`. Runtime signals are visible `ucsi` trace events that show command results, connector changes, registration-time connector state, and altmode SVID/mode/VDO data.
