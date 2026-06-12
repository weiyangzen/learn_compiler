# Research: sources/linux/drivers/platform/x86/acer-wireless.c

## Purpose
This small ACPI platform driver reports Acer airplane-mode hotkey events as Linux input `KEY_RFKILL` events.

## Important APIs/data structures
The ACPI match table binds HID `10251229`. `acer_wireless_notify()` is the ACPI device notify callback. Probe creates a managed input device named `Acer Wireless Radio Control` with host-bus IDs and `KEY_RFKILL` capability.

## Control flow
Probe allocates and configures the input device, stores it in platform drvdata, registers it, and installs an ACPI notify handler. The notify handler accepts event `0x80`, emits a press and release of `KEY_RFKILL`, and logs unknown events. Remove unregisters the notify handler; devm input allocation handles device cleanup.

## Dependencies
The driver depends on ACPI platform-device enumeration, ACPI notify handlers, input core, platform devices, and PCI vendor IDs for the input device identity.

## Integration points
It binds through ACPI modalias data and integrates with userspace through the input subsystem. It is built from `drivers/platform/x86/Makefile` under `CONFIG_ACER_WIRELESS`.

## Risks
Only event `0x80` is recognized, so firmware variants using other event IDs will only log notices. The driver emits a stateless key pulse rather than managing rfkill state directly; userspace or other rfkill infrastructure must interpret the hotkey.

## Test/build signals
Build requires `CONFIG_ACER_WIRELESS`, ACPI, and INPUT. Runtime signals include input device registration, ACPI notify handler installation, debug logs for event `0x80`, notice logs for unknown events, and observed `KEY_RFKILL` input events.
