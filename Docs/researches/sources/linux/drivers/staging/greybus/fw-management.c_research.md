# Research: sources/linux/drivers/staging/greybus/fw-management.c

## Purpose
`fw-management.c` implements the Greybus Firmware Management protocol and exposes a userspace character-device ioctl interface for reading firmware versions, loading/validating interface firmware, updating backend firmware, setting operation timeout, and triggering mode switch.

## Important APIs/Data Structures
- `struct fw_mgmt` stores per-interface state: connection, kref, request IDA, completion, cdev, device node, timeout, disable/mode flags, and pending firmware status fields.
- `fw_mgmt_fops` exposes `.open`, `.release`, and `.unlocked_ioctl`.
- Ioctl ABI comes from `greybus_firmware.h`.
- `gb_fw_mgmt_request_handler()` handles asynchronous Greybus completion notifications for loaded interface firmware and backend update completion.
- `fw_mgmt_init()`/`fw_mgmt_exit()` register class and char-device region.

## Control Flow
Global init registers class `gb_fw_mgmt` and reserves up to `U8_MAX` minors. Per-connection init allocates `fw_mgmt`, initializes synchronization, links it into a global list, enables the connection, allocates a minor, adds a cdev, and creates a class device named `gb-fw-mgmt-%d`.

Ioctls are serialized under `fw_mgmt->mutex`, rejected after disconnect or mode-switch start, and wrapped in bundle runtime PM. Synchronous version queries directly call Greybus operations. Load/validate and backend update allocate request ids, send requests, then wait on a completion filled by unsolicited Greybus request handlers. Mode switch requires successfully loaded interface firmware and calls `gb_interface_request_mode_switch()`.

Connection exit removes the device node and cdev, marks the object disabled under mutex, disables the connection, removes it from the global lookup list, and drops the owning kref.

## Dependencies
- Greybus connection operations, interface mode switching, and runtime PM.
- Linux cdev, class, IDA, list, mutex, completion, kref, and user-copy APIs.
- UAPI structures and ioctl numbers in `greybus_firmware.h`.

## Integration Points
- `fw-core.c` creates and initializes the management connection.
- Userspace talks through `/dev` class devices created under `gb_fw_mgmt`.
- Firmware download may be used by the remote side after management load/update requests, but this file coordinates only the management protocol.

## Risks
- A single `completion` object is reused for interface and backend operations; ioctl serialization prevents overlap, so removing that serialization would break assumptions.
- Timeout returns do not clearly cancel in-flight remote work; late Greybus completion messages may update state after userspace has seen `-ETIMEDOUT`.
- `strscpy_pad()` truncation is treated as error for request tags, but version response truncation logs and returns success.
- Mode switch starts a disconnect-sensitive sequence and blocks later ioctls.

## Test/Build Signals
- Build requires ioctl definitions from `greybus_firmware.h`.
- Runtime validation should cover char-device creation/removal, all ioctl commands, timeout setting rejection for zero, invalid request ids in callbacks, disconnect during ioctl, and mode-switch gating.
