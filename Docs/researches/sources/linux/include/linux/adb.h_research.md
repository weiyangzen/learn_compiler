# Research: sources/linux/include/linux/adb.h

## Purpose
This header defines the kernel interface for Apple Desktop Bus requests, device IDs, low-level drivers, client notifications, and bus operations.

## Important APIs/Data Structures
`struct adb_request` carries command data, reply buffers, flags, completion callback, and queue linkage. `struct adb_ids` lists handler IDs. `struct adb_driver` defines low-level probe/init/request/autopoll/poll/reset callbacks. Public APIs include `adb_request()`, register/unregister, polling/input/reset, handler changes, and info lookup.

## Control Flow
Clients build an ADB request and submit it with flags controlling reply, sync, and no-send behavior. Low-level drivers send or poll requests, and completion callbacks report results. Bus reset events notify registered clients before and after reset.

## Dependencies
It depends on UAPI ADB definitions and Linux blocking notifier infrastructure.

## Integration Points
Mac/PowerPC input and platform drivers use this for keyboard, mouse, and other ADB devices.

## Risks
Fixed 32-byte command/reply buffers require bounds discipline. Sync requests and polling can interact with driver lock ordering. Notifier clients must not block reset progress incorrectly.

## Test/Build Signals
Build signals come from ADB platform/input drivers. Runtime signals include request completion, device registration, autopoll behavior, and reset re-enumeration.
