# Research: sources/linux/drivers/staging/greybus/log.c

## Purpose
`log.c` implements the Greybus log protocol. It receives log strings from a Greybus module and prints them through kernel dynamic debug.

## Important APIs/Data Structures
- `struct gb_log` stores the single Greybus connection.
- `gb_log_request_handler()` validates incoming `GB_LOG_TYPE_SEND_LOG` requests and logs the message.
- `gb_log_probe()` and `gb_log_disconnect()` manage the one-CPort Greybus bundle lifecycle.

## Control Flow
Probe accepts only bundles with one CPort using `GREYBUS_PROTOCOL_LOG`, allocates state, creates a connection with the request handler, stores bundle driver data, and enables the connection. The request handler rejects unknown types, too-small payloads, length mismatches, zero-length messages, and messages longer than `GB_LOG_MAX_LEN`; it ensures null termination and prints with `dev_dbg()`. Disconnect disables/destroys the connection and frees state.

## Dependencies
- Greybus core operations and log protocol structures from `<linux/greybus.h>`.
- Linux module, slab, kernel logging, and uaccess/sizes headers.

## Integration Points
- Registers as Greybus driver `log` for `GREYBUS_CLASS_LOG`.
- Uses dynamic debug via `dev_dbg()` to reduce denial-of-service risk from remote log spam.

## Risks
- The handler writes a null byte into the request payload at `msg[len - 1]`; this assumes the payload buffer is mutable.
- Logs are intentionally debug-level only, so messages are invisible unless dynamic debugging is enabled.
- Length checks reject zero-length logs and enforce strict payload size equality.

## Test/Build Signals
- Build requires Greybus log protocol definitions.
- Runtime tests should cover valid logs, wrong request type, short payloads, length mismatch, zero length, oversized length, and disconnect cleanup.
