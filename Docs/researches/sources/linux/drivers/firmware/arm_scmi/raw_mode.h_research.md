# Research: sources/linux/drivers/firmware/arm_scmi/raw_mode.h

## Purpose
`raw_mode.h` declares the SCMI raw-mode interface used by the SCMI core to initialize debugfs raw injection/snooping support and to report received raw messages or errors back into raw queues.

## Important APIs/Data Structures
The queue enum defines `SCMI_RAW_REPLY_QUEUE`, `SCMI_RAW_NOTIF_QUEUE`, `SCMI_RAW_ERRS_QUEUE`, and `SCMI_RAW_MAX_QUEUE`.

`scmi_raw_mode_init()` creates a raw-mode instance for one SCMI handle, debugfs root, channel set, transport descriptor, and TX capacity.

`scmi_raw_mode_cleanup()` tears the instance down.

`scmi_raw_message_report()` records valid responses or notifications into raw queues.

`scmi_raw_error_report()` records timed-out or unexpected received messages after fetching their payload from the transport.

## Control Flow
The SCMI core conditionally initializes raw mode, stores the opaque pointer returned by `scmi_raw_mode_init()`, and passes that pointer back into report/cleanup hooks from RX, error, and teardown paths.

## Dependencies
The header includes `common.h`, which supplies `struct scmi_handle`, `struct scmi_desc`, `struct scmi_xfer`, and `struct scmi_chan_info`.

## Integration Points
It is the boundary between raw-mode implementation in `raw_mode.c` and the SCMI core. Transport-specific data is intentionally opaque except through the core descriptors and channel info.

## Risks
The API accepts an opaque `void *` raw handle, so callers must preserve the exact pointer returned from initialization and stop using it after cleanup. Queue indexes must match the enum values used by `raw_mode.c`.

## Test/Build Signals
Compile coverage depends on raw-mode configuration in the SCMI core. Runtime validation is through the debugfs `raw` directory and successful receipt of reply, notification, and error entries.
