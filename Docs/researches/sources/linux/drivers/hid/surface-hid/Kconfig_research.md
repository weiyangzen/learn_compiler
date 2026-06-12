# Research: sources/linux/drivers/hid/surface-hid/Kconfig

## Purpose
This Kconfig fragment defines Surface System Aggregator Module HID transport options. It exposes user-selectable support for newer generic SSAM HID devices and legacy Surface keyboard HID transport, plus an internal common core symbol.

## Important APIs/Data Structures
The configuration symbols are `SURFACE_HID`, `SURFACE_KBD`, and `SURFACE_HID_CORE`. `SURFACE_HID` is a tristate depending on `SURFACE_AGGREGATOR_REGISTRY` and selecting `SURFACE_HID_CORE`. `SURFACE_KBD` is a tristate for Surface Laptop 1/2 legacy keyboard transport and also selects the core. `SURFACE_HID_CORE` is a hidden tristate built only when selected.

## Control Flow
There is no runtime control flow. Build-time selection flows from the menu dependency on `SURFACE_AGGREGATOR`; enabling either transport selects the shared core object. The help text directs users to enable the generic transport for 7th-generation Surface models and the keyboard transport for Surface Laptop 1 and 2.

## Dependencies
The menu depends on `SURFACE_AGGREGATOR`. The generic driver additionally depends on `SURFACE_AGGREGATOR_REGISTRY`; the legacy keyboard driver relies on the core and its platform/ACPI matching path.

## Integration Points
These symbols feed `surface-hid/Makefile`, controlling compilation of `surface_hid_core.o`, `surface_hid.o`, and `surface_kbd.o`. They integrate the Surface HID transports into the broader HID and Surface Aggregator build.

## Risks
Misconfigured dependencies can build a transport without the SSAM infrastructure it needs. Because `SURFACE_HID_CORE` is hidden, users cannot build it alone, which is correct for the current code but means any future shared users must select it explicitly. Help text is model-specific and should stay aligned with supported devices.

## Test/Build Signals
Kconfig testing should cover `m` and `y` combinations for both transports, including the core being selected automatically. Build signals are successful object inclusion through the Makefile and absence of unresolved SSAM or HID symbols.
