# Research: sources/linux/drivers/firmware/arm_scmi/Kconfig

## Purpose

This Kconfig file defines the Arm SCMI protocol stack options, debug and raw-mode facilities, transport/vendor submenus, quirks, and the SCMI system power control driver.

## Important APIs/Data Structures

- `ARM_SCMI_PROTOCOL` is the main tristate option for the SCMI protocol library.
- `ARM_SCMI_NEED_DEBUGFS`, `ARM_SCMI_RAW_MODE_SUPPORT`, `ARM_SCMI_RAW_MODE_SUPPORT_COEX`, and `ARM_SCMI_DEBUG_COUNTERS` control testing and observability features.
- `ARM_SCMI_QUIRKS` enables platform-specific firmware workaround support.
- `ARM_SCMI_POWER_CONTROL` enables the separate system power control driver.
- `source` statements include transport and vendor-specific SCMI Kconfig files.

## Control Flow

- The file opens an SCMI menu and defines the main protocol option.
- Debug, raw mode, counters, and quirks options are only visible under `if ARM_SCMI_PROTOCOL`.
- Transport and i.MX vendor submenus are sourced inside the main protocol condition.
- The power control driver option is declared after the main protocol block and can also build under compile-test conditions with OF.

## Dependencies

- Depends on Arm, Arm64, or compile-test for the core SCMI protocol stack.
- Debug options depend on `DEBUG_FS`; quirks depend on `JUMP_LABEL` or compile-test.
- Power control depends on the SCMI protocol or compile-test plus OF.
- Transport dependencies are delegated to `drivers/firmware/arm_scmi/transports/Kconfig`.

## Integration Points

- Drives `drivers/firmware/arm_scmi/Makefile` object selection for core, driver, protocol, transport, quirks, raw mode, and power-control objects.
- Enables client drivers to consume SCMI protocols through the protocol library.
- Raw mode support integrates with debugfs testing workflows but can intentionally inhibit normal SCMI driver interactions.

## Risks

- Raw mode coexistence is explicitly risky for compliance testing because normal clients can interfere with injected raw messages.
- Misaligned dependencies between transports and core can lead to selected protocol support without a usable transport.
- Default-enabled quirks need careful platform matching to avoid applying firmware workarounds too broadly.

## Test/Build Signals

- Build signal: selecting `ARM_SCMI_PROTOCOL` builds the SCMI bus/core and module objects plus enabled transports.
- Debug signal: selecting raw mode or debug counters should create the needed debugfs support symbols and objects.
- Configuration signal: disabling raw-mode coexistence should cause SCMI bus device requests to be rejected while raw mode is active.
