# Research: sources/linux/drivers/platform/x86/amd/hsmp/acpi.c

## Purpose
`acpi.c` is the ACPI probing front end for AMD HSMP. It discovers mailbox MMIO resources and offsets from ACPI, initializes per-socket HSMP state, registers sysfs attributes, and shares the common misc device.

## Important APIs/Data Structures
It uses `struct hsmp_socket` and `struct hsmp_plat_device` from `hsmp.h`, plus local `struct hsmp_sys_attr` to bind sysfs attributes to HSMP message IDs. ACPI parsing reads `_CRS` fixed memory and `_DSD` mailbox packages with UUID `b74d619d-5707-48bd-a69f-4ea2871fc2f6`.

## Control Flow
Probe obtains the common platform state, allocates socket storage once, then calls `init_acpi`. `init_acpi` parses UID into a socket index, maps mailbox MMIO from `_CRS`, reads offsets from `_DSD`, tests HSMP, caches protocol version, optionally maps the protocol-v6 metrics table, creates hwmon sensors, and stores socket data as driver data. The first successful probe registers the common misc char device. Remove deregisters that misc device once.

## Dependencies
Dependencies include ACPI resource walking and object evaluation, uncacheable MMIO mapping, sysfs attribute groups, topology package count, and common HSMP exports.

## Integration Points
The driver binds ACPI HID `AMDI0097`, creates per-device sysfs telemetry attributes, exposes `metrics_bin` for protocol v6, optionally registers hwmon power sensors, and imports the `AMD_HSMP` namespace.

## Risks
UID parsing assumes an `IDxx` string. `_DSD` validation depends on exact property names and nonzero offsets, so malformed firmware prevents probing. Multi-socket state is global, and remove deregisters the shared misc device whenever the first probed device is removed.

## Test/Build Signals
Runtime tests should cover ACPI `_CRS`/`_DSD` parsing, socket UID bounds, HSMP test command response, sysfs reads for each message, protocol-v6 metrics visibility, hwmon registration, and unload/reprobe on multi-socket systems.
