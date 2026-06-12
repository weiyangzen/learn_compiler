# Research: sources/linux/drivers/firmware/arm_scmi/Makefile

## Purpose

This Makefile assembles the Arm SCMI bus core, main protocol driver, protocol implementations, optional debug/quirk support, transports, and power-control driver.

## Important APIs/Data Structures

- `scmi-bus-y = bus.o` builds the SCMI protocol bus core.
- `scmi-driver-y = driver.o notify.o` builds the main SCMI driver and notification support, with optional `quirks.o` and `raw_mode.o`.
- `scmi-transport-*` adds shared-memory and message transport helpers when transport capability symbols are enabled.
- `scmi-protocols-y` lists protocol implementations including `base.o`, `clock.o`, `perf.o`, `power.o`, `reset.o`, `sensors.o`, `system.o`, `voltage.o`, `powercap.o`, and `pinctrl.o`.
- `scmi-core.o`, `scmi-module.o`, transport subdirectories, vendor subdirectories, and `scmi_power_control.o` are emitted from config-controlled rules.

## Control Flow

- Kbuild groups `bus.o` into `scmi-core`.
- It groups the main driver, notifications, enabled optional features, protocols, and enabled transport helper objects into `scmi-module`.
- When `ARM_SCMI_PROTOCOL` is enabled, Kbuild descends into transport and vendor directories and builds both core and module objects.
- `ARM_SCMI_POWER_CONTROL` separately builds the power-control object.

## Dependencies

- Depends on symbols from `arm_scmi/Kconfig` and transport sub-Kconfig files.
- Depends on source files for each protocol listed in `scmi-protocols-y`.
- Depends on Kbuild multi-object target semantics for `*-objs`.

## Integration Points

- Connects the SCMI Kconfig menu to all protocol implementation files.
- Ensures the bus layer can initialize separately from the module containing protocol logic.
- Integrates transport implementations and vendor extensions under the same main SCMI protocol option.

## Risks

- Adding a protocol source without updating `scmi-protocols-y` leaves it unbuilt.
- Optional raw mode and quirks objects must match their config guards or unresolved symbols can appear.
- Subdirectory traversal under the main protocol option means transport Kconfig and Makefile rules must remain coordinated.

## Test/Build Signals

- Build signal: enabling `ARM_SCMI_PROTOCOL` produces `scmi-core` and `scmi-module` and visits transport/vendor directories.
- Build signal: enabling debug/raw/quirk options adds their corresponding objects to `scmi-module`.
- Regression signals include missing protocol ops at runtime, unresolved references from optional features, or absent `scmi_power_control` when its config is selected.
