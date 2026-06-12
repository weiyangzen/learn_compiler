# Research: sources/linux/drivers/sbus/char/Kconfig

## Purpose
Defines the user-selectable configuration menu for miscellaneous Linux/SPARC character drivers.

## Important APIs/Data Structures
Kconfig symbols are `SUN_OPENPROMIO`, `OBP_FLASH`, `TADPOLE_TS102_UCTRL`, `BBC_I2C`, `ENVCTRL`, `DISPLAY7SEG`, and `ORACLE_DAX`. Several options depend on `SPARC64`, `PCI`, or both, and `ORACLE_DAX` defaults to module.

## Control Flow
The menu exposes each driver as a tristate. Selected symbols feed the Makefile to compile the matching object, while dependency clauses hide unsupported drivers on nonmatching platforms.

## Dependencies
Depends on the architecture and bus symbols referenced by each entry, especially SPARC/SPARC64 and PCI for the hardware-specific drivers.

## Integration Points
The symbols map directly to `drivers/sbus/char/Makefile` object rules and to platform-specific user ABIs such as `/dev/openprom`, `/dev/envctrl`, `/dev/flash`, `/dev/d7s`, `/dev/uctrl`, BBC environment control, and `/dev/dax*`.

## Risks
Incorrect dependencies can expose drivers on platforms where firmware nodes, register mappings, or hypervisor APIs are absent. `ORACLE_DAX` defaulting to module means SPARC64 builds may compile it unless explicitly disabled.

## Test/Build Signals
Use configuration builds that toggle each symbol as built-in and module where allowed. Confirm dependency gating prevents BBC, ENVCTRL, DISPLAY7SEG, and OBP_FLASH on unsupported configurations.
