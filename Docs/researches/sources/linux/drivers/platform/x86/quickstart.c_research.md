# Research: sources/linux/drivers/platform/x86/quickstart.c

## Purpose
`quickstart.c` implements the ACPI Direct App Launch button driver for `PNP0C32` devices. It exposes each button as an input device with a generic scancode and publishes the vendor-defined button ID through sysfs so userspace can assign meaning.

## Important APIs/Data Structures
`struct quickstart_data` stores the ACPI/platform device, input lock, input device, generated names, and GHID-derived button id. `quickstart_keymap` maps scancode `0x1` to `KEY_UNKNOWN`, expecting userspace remapping. The sysfs attribute is `button_id`.

## Control Flow
`quickstart_probe()` validates an ACPI handle, allocates state, initializes wakeup before evaluating GHID, parses the GHID buffer as 1/2/4-byte little-endian ID, allocates and registers an input device, installs an ACPI notify handler, and registers a devm cleanup action. `quickstart_notify()` reports runtime notify `0x80` as a key event and emits an ACPI netlink event.

## Dependencies
The driver depends on ACPI platform enumeration, input sparse-keymap, sysfs attribute groups, mutexes, and unaligned little-endian helpers.

## Integration Points
It binds to ACPI `PNP0C32` devices through a platform driver. Input events are intentionally generic; udev hwdb or other userspace policy can remap by device and scancode. ACPI netlink events preserve compatibility for listeners of direct app launch events.

## Risks
GHID evaluation can trigger pending wake notifications, so ordering around `device_init_wakeup()` matters. Unexpected GHID buffer sizes fail probe. Unknown notify values are only logged. The driver does not encode vendor button semantics in-kernel.

## Test/Build Signals
Build requires ACPI and input support. Runtime validation includes a `Quickstart Button <id>` input device, a readable `button_id` attribute, and generated key/netlink events after ACPI notify `0x80`.
