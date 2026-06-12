# Research: sources/linux/include/uapi/linux/rfkill.h

## Purpose
Defines the `/dev/rfkill` event ABI and ioctls for radio kill-switch state reporting and control.

## Important APIs/Data Structures
Exports rfkill type, operation, and hard-block reason enums; `struct rfkill_event` for the original event layout; `struct rfkill_event_ext` for extended reason reporting; event-size constants; and ioctls `RFKILL_IOCTL_NOINPUT` and `RFKILL_IOCTL_MAX_SIZE`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 2 ioctl-style command encodings. Representative structs: `rfkill_event`, `rfkill_event_ext`. Representative enums: `rfkill_type`, `rfkill_operation`, `rfkill_hard_block_reasons`. Representative macros: `_UAPI__RFKILL_H`, `RFKILL_STATE_SOFT_BLOCKED`, `RFKILL_STATE_UNBLOCKED`, `RFKILL_STATE_HARD_BLOCKED`, `RFKILL_EVENT_SIZE_V1`, `RFKILL_IOC_MAGIC`, `RFKILL_IOC_NOINPUT`, `RFKILL_IOCTL_NOINPUT`, `RFKILL_IOC_MAX_SIZE`, `RFKILL_IOCTL_MAX_SIZE`.

## Control Flow
Userspace reads rfkill events, writes change requests, may disable input handling, and can opt into a larger event size before reading extended events with hard-block reasons.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`. Include guard: `_UAPI__RFKILL_H`. Representative ioctl commands: `RFKILL_IOCTL_NOINPUT`, `RFKILL_IOCTL_MAX_SIZE`.

## Integration Points
Used by NetworkManager, systemd-rfkill, desktop radio toggles, Wi-Fi/Bluetooth WWAN drivers, and the rfkill core.

## Risks
The header documents an ABI regression around struct extension; readers must negotiate max size to use `rfkill_event_ext`. Changing the original event layout would break existing daemons.

## Test/Build Signals
Signals include rfkill userspace compile tests, event read/write tests, max-size negotiation tests, noinput ioctl tests, and compatibility checks with readers expecting `RFKILL_EVENT_SIZE_V1`.
