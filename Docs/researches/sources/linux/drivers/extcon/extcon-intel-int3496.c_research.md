# Research: sources/linux/drivers/extcon/extcon-intel-int3496.c

## Purpose
This platform driver supports Intel INT3496 ACPI devices used to control USB OTG ID detection, VBUS enable, and USB mux GPIOs on Bay Trail/Cherry Trail systems. It reports USB host state through extcon.

## Important APIs and Data Structures
`struct int3496_data` stores GPIO descriptors for USB ID, VBUS enable, and USB mux, an optional VBUS boost regulator, delayed work, IRQ number, and extcon device. ACPI GPIO mappings translate indexed ACPI GPIO resources into named GPIO consumers.

## Control Flow
Probe installs ACPI GPIO mappings, allocates private state, initializes managed delayed work, obtains the ID GPIO, maps it to an IRQ, obtains optional VBUS and mux GPIOs or falls back to an optional regulator, registers extcon, requests a threaded both-edge IRQ, then queues and flushes initial ID processing. The IRQ debounces via delayed work. The work reads the ID pin, sets mux/VBUS or regulator state, and updates `EXTCON_USB_HOST`.

## Dependencies
The driver depends on ACPI, GPIOLIB, extcon provider APIs, regulators, interrupts, and devm work helpers.

## Integration Points
It binds to ACPI HID `INT3496` or platform ID `intel-int3496`. Other drivers, notably AXP288 extcon, can find this extcon by ACPI device name to use the ID-pin state for USB role decisions.

## Risks
Some GPIOs are optional, so host-mode power control may depend on regulator availability. The code treats ID value `0` as host and `1` as peripheral; incorrect GPIO polarity firmware would invert behavior. Shared IRQ and nonexclusive ID GPIO flags reflect platform quirks and should be changed cautiously.

## Test and Build Signals
Build requires ACPI and GPIO support. Runtime signals include successful ID GPIO IRQ registration, extcon host state changes on ID pin toggles, VBUS/mux GPIO output changes, and regulator enable/disable when no VBUS GPIO is present.
