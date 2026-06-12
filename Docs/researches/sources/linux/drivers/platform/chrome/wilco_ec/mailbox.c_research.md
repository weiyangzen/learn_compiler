# Research: sources/linux/drivers/platform/chrome/wilco_ec/mailbox.c

## Purpose
This file implements the Wilco EC mailbox protocol. It prepares request headers and checksums, writes request data through the MEC interface, starts EC transactions through I/O ports, waits for completion, validates responses, and copies response payloads for higher-level Wilco drivers.

## Important APIs/Data Structures
The exported API is `wilco_ec_mailbox(struct wilco_ec_device *ec, struct wilco_ec_message *msg)`. `struct wilco_ec_request` and `struct wilco_ec_response` come from Wilco EC platform data. Local constants define mailbox version, protocol version, start command, timeout, and command/status bits.

## Control Flow
`wilco_ec_mailbox` locks `ec->mailbox_lock`, places a prepared request at the start of `ec->data_buffer`, and calls `wilco_ec_transfer`. Preparation zeroes the request, fills protocol fields, sets data size, and computes the negative 8-bit checksum over header and request data.

Transfer writes request header and payload into MEC memory, writes `EC_MAILBOX_START_COMMAND` to the command port, optionally returns immediately for `WILCO_EC_FLAG_NO_RESPONSE`, polls command bits until not pending/busy or timeout, checks the Host Data flag, reads the full response buffer, validates checksum, EC result, fixed data size, and requested response length, then copies the requested bytes to the caller.

## Dependencies
The file depends on Wilco EC platform data, low-level `cros_ec_lpc_io_bytes_mec`, I/O port accessors, jiffies timeouts, sleeps, and the shared data buffer allocated by `core.c`.

## Integration Points
All Wilco feature drivers use this function: sysfs, properties, keyboard LEDs, telemetry, and debugfs. It serializes access across those users with the core mailbox mutex.

## Risks
The response validation requires `rs->data_size == EC_MAILBOX_DATA_SIZE`, so firmware changes to variable response sizes would break this driver. `wilco_ec_transfer` reads the full maximum response every time. Commands marked no-response skip completion validation entirely. Timeout and checksum failures surface as generic negative errors to callers.

## Test/Build Signals
Build with the Wilco EC core. Test checksum generation, successful request/response, no-response commands, pending/busy timeout, bad Host Data flag, response checksum failure, EC result failure, short response detection, and concurrent callers serializing on `mailbox_lock`.
