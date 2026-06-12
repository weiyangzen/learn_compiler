# Research: sources/linux/drivers/usb/storage/karma.c

## Purpose
`karma.c` is a usb-storage subdriver for the Rio Karma music player. It wraps the normal Bulk transport with Rio-specific commands that enter and leave storage mode around selected SCSI operations.

## Important APIs/Data Structures
- `RIO_PREFIX`, `RIO_SEND_LEN`, `RIO_RECV_LEN`, and command constants define the device command protocol.
- `struct karma_data` is stored in `us->extra` and tracks whether the device is currently in storage mode plus a receive buffer for acknowledgements.
- `rio_karma_send_command()` sends 40-byte command packets, receives 512-byte responses, handles sequence numbers, and retries until the expected sequence appears or a timeout expires.
- `rio_karma_transport()` is the installed transport wrapper.

## Control Flow
- `karma_probe()` performs standard usb-storage probe setup, then installs `us->transport_name = "Rio Karma/Bulk"`, `us->transport = rio_karma_transport`, and `us->transport_reset = usb_stor_Bulk_reset`.
- `rio_karma_init()` allocates per-device data, allocates the response buffer, registers the destructor, sends `RIO_ENTER_STORAGE`, and marks the device as in storage mode.
- `rio_karma_transport()` sends `RIO_ENTER_STORAGE` before the first `READ_10` when not already in storage mode, then delegates to `usb_stor_Bulk_transport()`.
- On `START_STOP`, the driver sends `RIO_LEAVE_STORAGE`, clears `in_storage`, and then sends `RIO_RESET`.
- All other SCSI commands pass directly to the normal Bulk transport.

## Dependencies
- Uses usb-storage Bulk transport, probe, reset, suspend/resume, and disconnect helpers.
- Uses SCSI opcode definitions for `READ_10` and `START_STOP`.
- Uses timing helpers (`jiffies`, `msecs_to_jiffies()`, `time_after()`, `msleep()`) for command acknowledgement polling.

## Integration Points
- The unusual-device table routes supported Rio Karma USB IDs to this subdriver.
- The init hook is expected to run through the usb-storage unusual-device machinery and populate `us->extra`.
- Normal block I/O remains handled by `usb_stor_Bulk_transport()` once the device is in the appropriate Rio mode.

## Risks
- `rio_karma_send_command()` uses a static sequence counter shared by invocations, so behavior depends on the single-command usb-storage execution model.
- If initialization sends `RIO_ENTER_STORAGE` successfully but later teardown occurs after a partial allocation failure, destructor behavior depends on usb-storage cleanup calling conventions.
- The command protocol depends on observed Rio acknowledgements and a six-second timeout; variants or slow devices may fail mode switching.
- Only `READ_10` and `START_STOP` are special-cased, so other host operations may see unexpected device mode if issued in unusual order.

## Test/Build Signals
- Build signals include valid `unusual_karma.h` expansion and successful use of `module_usb_stor_driver()`.
- Runtime debug messages show Rio command send/fail events and transport LUN behavior.
- Tests should cover init mode entry, normal bulk reads after mode entry, start/stop mode exit and reset, command timeout behavior, and disconnect cleanup of `data->recv`.
