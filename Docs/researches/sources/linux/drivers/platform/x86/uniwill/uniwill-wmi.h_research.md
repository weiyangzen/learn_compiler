# Research: sources/linux/drivers/platform/x86/uniwill/uniwill-wmi.h

## Purpose
Provides shared Uniwill WMI event code definitions and function declarations for registering the WMI event driver and per-device notifiers.

## Important APIs/Data Structures
The header defines many `UNIWILL_OSD_*` numeric constants for lock keys, touchpad, radio, lightbar, keyboard illumination, battery, performance, microphone, and other firmware events. It declares `devm_uniwill_wmi_register_notifier()`, `uniwill_wmi_register_driver()`, and `uniwill_wmi_unregister_driver()`.

## Control Flow
No runtime flow exists in the header. It gives `uniwill-acpi.c` stable symbolic names for event values received from `uniwill-wmi.c`.

## Dependencies
Includes `linux/init.h` for init/exit annotations and forward-declares `struct device` and `struct notifier_block`.

## Integration Points
Shared by the Uniwill WMI event transport and ACPI/platform driver. Event values map into the sparse keymap and special notifier handling in `uniwill-acpi.c`.

## Risks
The constants encode firmware ABI values; changing them breaks event decoding. Some events are documented as ignored or uncertain by the consumer, so adding behavior should be hardware-validated.

## Test/Build Signals
Compilation catches declaration mismatches. Runtime validation is event-specific: pressing hotkeys should generate the expected sparse keymap event or special handling path.
