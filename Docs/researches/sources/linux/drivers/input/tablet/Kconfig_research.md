# Research: sources/linux/drivers/input/tablet/Kconfig

## Purpose
This Kconfig file defines the tablet driver selection menu under the input subsystem. It gates USB tablet drivers and the Wacom protocol 4 serial tablet driver.

## Important APIs/Data Structures
The main symbol is `INPUT_TABLET`, a menu-only boolean that enables display of the contained options. Driver symbols are `TABLET_USB_ACECAD`, `TABLET_USB_AIPTEK`, `TABLET_USB_HANWANG`, `TABLET_USB_KBTAB`, `TABLET_USB_PEGASUS`, and `TABLET_SERIAL_WACOM4`.

## Control Flow
When `INPUT_TABLET` is enabled, individual tristate options become visible. USB tablet options depend on `USB_ARCH_HAS_HCD` and select `USB`. The serial Wacom option selects `SERIO`, making the serio bus available for the matching protocol driver.

## Dependencies
This file depends on Kconfig's menu, tristate, `depends on`, and `select` semantics. It assumes the wider input menu includes this file and that the Makefile maps symbols to objects.

## Integration Points
Each symbol feeds `drivers/input/tablet/Makefile`, where enabled options compile the corresponding `.o` file. Help text also points users toward event or mousedev interfaces for consuming tablet events.

## Risks
Because USB options select `USB`, enabling a tablet driver can pull USB support into the build. `INPUT_TABLET` itself is documented as not affecting the kernel, so build behavior depends on child symbols rather than the menu symbol.

## Test/Build Signals
Configuration signals are visible menu entries and generated `CONFIG_TABLET_*` values. Build signals are the expected objects being compiled as built-in or modules, with module names matching the help text.
