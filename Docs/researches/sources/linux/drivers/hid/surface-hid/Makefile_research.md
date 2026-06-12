# Research: sources/linux/drivers/hid/surface-hid/Makefile

## Purpose
This Makefile maps Surface HID Kconfig symbols to object files.

## Important APIs/Data Structures
The object mappings are `surface_hid_core.o` for `CONFIG_SURFACE_HID_CORE`, `surface_hid.o` for `CONFIG_SURFACE_HID`, and `surface_kbd.o` for `CONFIG_SURFACE_KBD`.

## Control Flow
There is no runtime flow. During kernel build, Kbuild includes each object when its corresponding config symbol is enabled as built-in or module.

## Dependencies
The Makefile depends on the Kconfig selections in the same directory. Source files themselves depend on HID and Surface Aggregator APIs, but this file only performs object selection.

## Integration Points
`surface_hid_core.o` is shared by both transport modules. The Kconfig file ensures the core is selected whenever either transport is enabled, so this Makefile should compile the core alongside them.

## Risks
If future source files are added without updating this Makefile, Kconfig selections will not produce complete modules. If the core selection is removed or renamed, transport objects may build without their exported core symbols.

## Test/Build Signals
Build signals are straightforward: enabling `CONFIG_SURFACE_HID` should compile `surface_hid.o` and `surface_hid_core.o`; enabling `CONFIG_SURFACE_KBD` should compile `surface_kbd.o` and `surface_hid_core.o`.
