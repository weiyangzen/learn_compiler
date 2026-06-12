# Research: sources/linux/drivers/ptp/ptp_vmclock.c

## Purpose

This file implements a platform driver for LM-safe VMclock devices. It maps a hypervisor-provided shared memory page, optionally exposes it through a misc device, and registers a read-only PTP clock when the shared ABI contains enough counter/time information.

## Important APIs/Data Structures

- `struct vmclock_state` stores the memory resource, mapped `struct vmclock_abi`, misc device, notification waitqueue, PTP info/clock, clocksource IDs, device index, and name.
- `vmclock_get_crosststamp()` reads the shared ABI under sequence-count validation and converts counter deltas into TAI `timespec64` values.
- `vmclock_ptp_register()` validates counter type and TAI/UTC offset semantics, then registers the PTP clock.
- `vmclock_miscdev_fops` exposes `open`, `release`, `mmap`, `read`, and `poll` for userspace access to the shared VMclock page.
- ACPI and OF probe helpers obtain the memory resource and notification mechanism.

## Control Flow

- Probe allocates state, obtains an ACPI or device-tree memory resource, validates minimum region size, maps shared memory, checks magic/size/version, allocates an ID, creates a name, initializes waitqueue and cleanup actions, and sets up notifications.
- If the ABI size is at least one page, probe registers a misc device whose read/mmap/poll operations expose the shared page.
- If the ABI includes time fields, probe attempts to register a PTP clock for supported ARM virtual counter or x86 TSC counter IDs.
- PTP `gettimex64()` calls `vmclock_get_crosststamp()` directly; `getcrosststamp()` wraps it with `get_device_system_crosststamp()`, with an x86 KVM clock fallback conversion when needed.
- Misc `read()` copies a stable snapshot by checking the ABI sequence count before and after copy; `poll()` wakes on ACPI/OF notifications when the notification-present flag is set.
- Cleanup removes ACPI notification handlers, unregisters the PTP clock and misc device, and frees the ID through devm actions.

## Dependencies

- VMclock UAPI ABI from `uapi/linux/vmclock-abi.h`.
- Platform, ACPI, OF, MMIO/memremap, miscdevice, mmap, poll, waitqueue, and interrupt infrastructure.
- PTP core and cross-timestamp APIs.
- Architecture cycle sources through `get_cycles()` and clocksource IDs; x86 builds may use pvclock/KVM clock helpers.

## Integration Points

- ACPI IDs include `AMZNC10C` and `VMCLOCK`; OF compatible is `amazon,vmclock`.
- Userspace can use the misc device to read or map the ABI page when the device exports at least a page.
- Time synchronization software can use the registered PHC when the shared ABI provides unambiguous TAI time or UTC time with a valid TAI offset.
- Notification support is optional and uses ACPI device notifications or an OF IRQ to wake poll waiters.

## Risks

- Time reads depend on the hypervisor-maintained sequence count and memory barriers; inconsistent updates can time out after `VMCLOCK_MAX_WAIT`.
- PTP registration rejects unreliable clocks, unsupported counter IDs, or ambiguous UTC/TAI data.
- x86 cross-timestamp fallback must convert TSC to KVM clock cycles when the system clocksource is KVM clock.
- Misc mmap only permits a single read-only page mapping at offset zero; userspace expecting larger mappings must use read.
- The final availability check uses misc minor/PTP presence to decide whether the device provides any usable interface, so minor value semantics are important.

## Test/Build Signals

- Build signal: requires the VMclock ABI, PTP core, platform infrastructure, and optional ACPI/OF support.
- Probe signal: valid ABI magic, size, and version should register a named `vmclockN` misc device, a PTP clock, or both.
- Runtime signal: PHC gettimex and precise cross-timestamp requests should succeed when the counter ID matches the architecture and the clock status is reliable.
- Misc signal: read should return stable ABI data, mmap should reject writable or non-page mappings, and poll should wake only when notifications are present.
- Failure signal: invalid magic/size/version, unreliable status, ambiguous time type, unsupported counter ID, or sequence timeout should produce clean probe or runtime errors.
