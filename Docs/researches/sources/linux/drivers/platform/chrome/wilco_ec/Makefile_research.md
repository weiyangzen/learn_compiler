# Research: sources/linux/drivers/platform/chrome/wilco_ec/Makefile

## Purpose
This Makefile maps Wilco EC Kconfig symbols to core and optional object files.

## Important APIs/Data Structures
The core `wilco_ec` module is composed of `core.o`, `keyboard_leds.o`, `mailbox.o`, `properties.o`, and `sysfs.o`. Optional modules are `wilco_ec_debugfs.o`, `wilco_ec_events.o`, and `wilco_ec_telem.o`.

## Control Flow
Kbuild includes `wilco_ec.o` when `CONFIG_WILCO_EC` is enabled. The optional object groups are included independently when their corresponding Kconfig symbols are enabled.

## Dependencies
The Makefile relies on the dependency checks in `Kconfig`; it does not express additional ordering or library dependencies itself.

## Integration Points
This build layout keeps the mailbox, sysfs, properties, and keyboard LED support in one core module while loading debugfs, event forwarding, and telemetry as separate platform drivers.

## Risks
Optional modules depend on platform devices created by the core driver, so enabling them without the core is blocked by Kconfig. The telemetry platform device receives a copy of the EC structure as platform data, so core and telemetry object boundaries matter for lifetime assumptions.

## Test/Build Signals
Build with each optional symbol enabled and disabled. Verify the resulting modules contain the expected objects and that optional platform drivers bind only when the core creates matching child devices.
