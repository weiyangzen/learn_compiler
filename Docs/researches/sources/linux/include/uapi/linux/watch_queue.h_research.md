# Research: sources/linux/include/uapi/linux/watch_queue.h

## Purpose
Defines the notification pipe/watch queue ABI for delivering kernel watch notifications, including metadata filters and key notifications.

## Important APIs/data structures
Exports `O_NOTIFICATION_PIPE`, watch queue ioctls, notification type/subtype enums, `struct watch_notification`, bit masks for `info`, filter structs, removal records, key notification subtypes, and `struct key_notification`.

## Control flow
User space creates a notification pipe, sizes it, installs filters, registers watch sources elsewhere, and reads notification records whose `info` field encodes length, watch ID, and type-specific flags.

## Dependencies
Includes `linux/types.h`, `linux/fcntl.h`, and `linux/ioctl.h`.

## Integration points
Integrates with keyrings and other kernel watch sources that publish events into notification pipes.

## Risks
Record length parsing and filter masks are critical; malformed interpretation can desynchronize readers. `O_NOTIFICATION_PIPE` reuses an open flag value with special pipe2 semantics.

## Test/build signals
Signals include pipe2 notification creation, filter ioctl tests, key add/update/revoke notification delivery, and removal notification handling.
