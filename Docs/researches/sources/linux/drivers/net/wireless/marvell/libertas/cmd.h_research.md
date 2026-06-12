# Research: sources/linux/drivers/net/wireless/marvell/libertas/cmd.h

## Purpose
This header defines the Libertas command queue interface and declares firmware command helper APIs. It is the contract between command producers, command response handling, and the common command engine in `cmd.c`.

## Important APIs/Data Structures
`struct cmd_ctrl_node` represents one queued firmware command. It contains list linkage, result, callback and callback argument, the command buffer pointer, and a wait queue plus wake flag for synchronous callers.

The `lbs_cmd` macro adjusts command sizes and calls `__lbs_cmd`; `lbs_cmd_with_response` uses `lbs_cmd_copyback` to copy firmware responses into the original command object. Declarations cover async and sync command submission, command buffer allocation/free, command execution/completion, response processing, event processing, and concrete helpers for hardware spec, channel, host sleep, sleep params, radio, MAC control, TX power, SNMP, deep sleep, monitor mode, RSSI, 11d, register access, and power save.

## Control Flow
There is no direct runtime flow in the header, but the macros shape synchronous command use. Callers prepare a firmware command structure with `hdr.size`, pass it to `lbs_cmd_with_response`, and receive the response copied back into the same structure. Async users pass a `struct cmd_header` and size to `lbs_cmd_async`.

## Dependencies
The header includes cfg80211, `host.h`, and `dev.h`, so it depends on firmware command structure definitions and `struct lbs_private`. It also exposes callbacks using `struct cmd_header`.

## Integration Points
`cfg.c`, `debugfs.c`, `ethtool.c`, `cmdresp.c`, main lifecycle code, and bus drivers include this header to submit commands or process responses/events. It ties `cmd.c` and `cmdresp.c` together through shared declarations.

## Risks
The `lbs_cmd` macro infers copyback size from the pointed-to object and rewrites `hdr.size`; misuse with an incorrectly typed pointer or wrong initial response size can truncate or over-copy response data. Callback ownership is implicit, so command nodes must not be freed before callbacks finish.

## Test/Build Signals
Compile all Libertas users to catch declaration drift. Runtime tests should exercise both macro-based synchronous commands and raw `__lbs_cmd` calls with variable response sizes, plus async callback cleanup.
