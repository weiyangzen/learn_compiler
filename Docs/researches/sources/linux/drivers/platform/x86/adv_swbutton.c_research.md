# Research: sources/linux/drivers/platform/x86/adv_swbutton.c

## Purpose
`adv_swbutton.c` exposes an Advantech ACPI software button device as a Linux input key. ACPI notifications for HID `AHC0310` are translated into `KEY_PROG1` press and release events.

## Important APIs/Data Structures
`struct adv_swbutton` stores the allocated `input_dev` and physical path string. The driver uses `devm_kzalloc`, `devm_input_allocate_device`, `input_set_capability`, `input_register_device`, ACPI notify handlers, and `module_platform_driver`.

## Control Flow
Probe allocates state, configures the input device name, phys path, host bus type, repeat capability, and `KEY_PROG1`, registers it, enables wakeup on the platform device, then installs an ACPI device notify handler. The notify callback fetches driver data and reports key down for event `0x85`, key up for event `0x86`, and debug-logs all other events. Remove unregisters the ACPI notify handler.

## Dependencies
The file depends on ACPI platform enumeration, the input subsystem, and platform device binding. It does not depend on other local platform/x86 AMD code.

## Integration Points
Integration is through the ACPI match table, input subsystem event stream, device wakeup state, and module alias generated from the ACPI table.

## Risks
Probe registers the input device before installing the ACPI handler; if handler installation fails, the devm input device will unwind, but wakeup state remains set until device removal. Notify assumes driver data and input device are present, so a late firmware notification during teardown depends on ACPI handler removal ordering.

## Test/Build Signals
Build requires ACPI, input, and platform device support. Runtime tests should verify ACPI HID binding, `evtest` or similar receipt of `KEY_PROG1` press/release events, unknown-notify debug behavior, and handler removal on module unload.
