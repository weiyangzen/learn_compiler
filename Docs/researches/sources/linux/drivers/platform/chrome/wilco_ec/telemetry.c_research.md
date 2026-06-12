# Research: sources/linux/drivers/platform/chrome/wilco_ec/telemetry.c

## Purpose
This optional Wilco EC driver exposes an allowlisted telemetry command channel as `/dev/wilco_telemN`. Userspace writes one validated request, then reads the raw EC response from the same open file description.

## Important APIs/Data Structures
`struct wilco_ec_telem_request` contains a command byte, reserved byte, and typed argument union. `check_telem_request` validates allowed telemetry commands and exact maximum argument sizes. `struct telem_device_data` owns the cdev/device, EC pointer, and single-open flag. `struct telem_session_data` stores per-open request, response buffer, and whether a response is pending.

## Control Flow
Module init registers a class, allocates a char-device range, and registers the platform driver. Probe allocates a minor, embeds a device and cdev, gets the EC pointer from platform data, and creates `/dev/wilco_telemN`. Open enforces one client with an atomic flag, takes a device reference, and allocates session state.

Write bounds the request size, copies userspace data, validates command/reserved/argument length, sends a `WILCO_EC_MSG_TELEMETRY` mailbox command with the full request structure and a 32-byte response buffer, and marks the session readable. Read requires a pending response and a count no larger than the response buffer, copies exactly the requested bytes, and clears the pending flag. Release frees session state and reopens the device for another client.

## Dependencies
The driver depends on Wilco EC mailbox, char devices, classes, IDA minor allocation, platform devices, userspace copy helpers, and module init/exit ordering.

## Integration Points
The core Wilco EC driver creates a `wilco_telem` platform device with EC platform data. Enterprise or diagnostics daemons consume the character device.

## Risks
Only one open file is allowed to preserve write/read pairing. The EC receives a full zero-padded request structure even if userspace wrote only the minimal command bytes. Read allows partial response reads by count and then drops the whole pending message. Device removal does not include an explicit existence flag, so open lifetime is managed by cdev/device refcounts.

## Test/Build Signals
Build with `CONFIG_WILCO_EC_TELEMETRY`. Test each allowlisted command, reserved-byte rejection, oversized request rejection, battery PPID `always1` validation, single-open enforcement, read before write returning `-ENODATA`, partial read behavior, mailbox failures, and remove while open.
