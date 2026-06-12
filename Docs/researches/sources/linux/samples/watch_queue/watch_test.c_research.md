# Research: sources/linux/samples/watch_queue/watch_test.c

## Purpose
`watch_test.c` demonstrates the watch queue notification API by creating a notification pipe, watching keyrings, and decoding key notifications from the pipe.

## Important APIs/data structures
It uses `pipe2(O_NOTIFICATION_PIPE)`, `IOC_WATCH_QUEUE_SET_SIZE`, `IOC_WATCH_QUEUE_SET_FILTER`, `keyctl(KEYCTL_WATCH_KEY, ...)`, `struct watch_notification_filter`, `struct watch_notification`, and `struct key_notification`.

## Control flow
`main()` creates a notification pipe, configures queue size and filter for all key notification subtypes, registers watches on the session and user keyrings, then calls `consumer()`. `consumer()` reads records, validates message length, prints notification headers, handles meta removal/loss events, and dispatches key changes to `saw_key_change()`.

## Dependencies
It depends on watch queue and key retention UAPI headers, raw keyctl syscall availability, notification pipe support, and readable keyrings.

## Integration points
The program connects keyring watchpoints to the generic watch queue delivery mechanism and is useful for observing kernel notification record framing.

## Risks
The fixed input buffer and per-record cap are sample choices; malformed lengths exit. `key_subtypes[n->subtype]` assumes known subtype values map to valid names and can print null for unexpected values.

## Test/build signals
Build through the watch queue sample makefile. Runtime success prints `read()` sizes and `KEY ... change=...` lines when watched keyrings change; unsupported kernel features fail in `pipe2`, ioctl, or keyctl setup.
