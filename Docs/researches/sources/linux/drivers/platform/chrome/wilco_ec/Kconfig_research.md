# Research: sources/linux/drivers/platform/chrome/wilco_ec/Kconfig

## Purpose
This Kconfig file defines the build-time options for ChromeOS Wilco Embedded Controller support and its optional debugfs, event, and telemetry companion drivers.

## Important APIs/Data Structures
The main symbol is `WILCO_EC`, a tristate driver for Wilco EC communication over an eSPI/MEC-style interface. Optional symbols are `WILCO_EC_DEBUGFS`, `WILCO_EC_EVENTS`, and `WILCO_EC_TELEMETRY`.

## Control Flow
Kconfig control flow is dependency gating: `WILCO_EC` requires x86 or compile-test, ACPI, `CROS_EC_LPC`, `LEDS_CLASS`, and I/O port support. The optional symbols depend on `WILCO_EC` and enable extra modules layered on the core mailbox driver.

## Dependencies
The configuration depends on ACPI firmware discovery, the Chrome EC LPC/MEC low-level interface, LED class support, and architecture support for I/O ports. Event and telemetry symbols do not add extra dependencies here beyond the core driver.

## Integration Points
The symbols feed the Wilco EC Makefile, selecting the core `wilco_ec` module and optional modules `wilco_ec_debugfs`, `wilco_ec_events`, and `wilco_ec_telem`.

## Risks
Because `WILCO_EC` requires `LEDS_CLASS`, the whole core driver is unavailable without LED class even if a system only needs mailbox/sysfs. Debugfs is explicitly described as raw arbitrary command access and should not be enabled for production images.

## Test/Build Signals
Build matrix should include built-in and module forms of `WILCO_EC`, optional feature combinations, and compile-test coverage. Configuration tests should ensure missing ACPI, LPC, LED class, or I/O port support hides the core option.
