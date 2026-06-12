# Research: sources/linux/drivers/platform/x86/dell/dell-smo8800.c

## Purpose
`dell-smo8800.c` is a Dell Latitude ACPI SMO88xx freefall driver. It exposes freefall events through a misc device named `/dev/freefall` and logs interrupt-thread notifications.

## Important APIs/Data Structures
`struct smo8800_device` stores the ACPI IRQ, an atomic event counter, miscdevice, single-open flag, waitqueue, and device pointer. File operations implement open, release, and blocking read. Interrupt handling uses a quick hardirq handler to count events and wake readers, plus a threaded handler for logging.

## Control Flow
Probe allocates state, registers `/dev/freefall`, retrieves IRQ 0 from the platform device, and requests a threaded rising-edge oneshot IRQ. `read()` requires at least one byte, clears the counter, waits for an interrupt, then returns a one-byte count capped at 255. Open enforces a single reader. Remove frees the IRQ and deregisters the misc device.

## Dependencies
The driver depends on ACPI platform matching through `smo8800_ids`, miscdevice, IRQ/threaded interrupt APIs, waitqueues, atomics, and user-copy helpers.

## Integration Points
It binds to the same SMO88xx ACPI IDs listed in `dell-smo8800-ids.h`. Userspace integrates by opening and reading `/dev/freefall`. It is built alongside `dell-lis3lv02d.c` under `CONFIG_DELL_SMO8800`.

## Risks
Only one userspace reader can open the misc device. The read path resets the counter before waiting, so events immediately before a read may be intentionally discarded. IRQ trigger flags assume rising-edge signaling from ACPI/platform resources.

## Test/Build Signals
Build requires ACPI/platform and misc/IRQ support. Runtime tests should verify device registration, IRQ acquisition, blocking read wakeup on freefall interrupt, single-open `-EBUSY`, and clean module removal.
