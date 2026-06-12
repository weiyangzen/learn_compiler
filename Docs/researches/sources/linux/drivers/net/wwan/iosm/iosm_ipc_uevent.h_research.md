# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_uevent.h

## Purpose
Defines the public IOSM uevent interface and modem event string constants used to notify user space about baseband state changes.

## Important APIs/Data Structures
Constants include `UEVENT_MDM_NOT_READY`, `UEVENT_ROM_READY`, `UEVENT_MDM_READY`, `UEVENT_CRASH`, `UEVENT_CD_READY`, `UEVENT_CD_READY_LINK_DOWN`, and `UEVENT_MDM_TIMEOUT`. `MAX_UEVENT_LEN` is 64. `struct ipc_uevent_info` carries the target device, formatted event buffer, and work item. The exported API is `ipc_uevent_send(struct device *dev, char *uevent)`.

## Control Flow
The header defines the data contract consumed by `iosm_ipc_uevent.c`: callers pass one of the event strings, and implementation formats it into an `IOSM_EVENT=` environment variable and schedules asynchronous delivery.

## Dependencies
Depends on Linux `struct device` and `struct work_struct` definitions from the surrounding kernel build context. It does not include headers directly beyond the guard.

## Integration Points
Included by IOSM modem lifecycle, crash, and coredump code that needs to report state transitions to user space.

## Risks
Event names are part of the user-space contract. Renaming them can break modem-manager rules or scripts. The API accepts a mutable `char *` even though constants are expected; callers should treat event contents as stable strings.

## Test/Build Signals
Compilation validates users of `ipc_uevent_send`. Runtime tests should watch uevents for each defined state and verify they remain within `MAX_UEVENT_LEN`.
