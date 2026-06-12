# Research: sources/linux/drivers/acpi/x86/s2idle.c

## Purpose
This file provides x86 ACPI-specific suspend-to-idle support for platforms exposing the Low Power S0 Idle (`PNP0D80`) interface. It discovers and validates the platform’s `_DSM` protocol, optionally checks device power constraints, sequences entry/exit notifications, and lets auxiliary drivers hook into the s2idle flow.

## Important APIs/Data Structures
- Module parameters `sleep_no_lps0` and `check_lps0_constraints` control whether the special LPS0 path is used and whether device constraints are checked.
- `lps0_device_handle`, `lps0_dsm_guid`, and function-mask globals cache discovered firmware support.
- `struct lpi_constraints` stores ACPI handles plus minimum required device D-state values.
- `struct acpi_s2idle_dev_ops` instances are registered in `lps0_s2idle_devops_head` through `acpi_register_lps0_dev()` and `acpi_unregister_lps0_dev()`.
- `acpi_s2idle_ops_lps0` is the platform ops table installed by `acpi_s2idle_setup()`.

## Control Flow
During setup, the file registers `lps0_handler` for `PNP0D80` and installs the ACPI s2idle ops. On first matching device attach, `lps0_device_attach()` validates one or more `_DSM` UUIDs:
- AMD systems use the AMD UUID and may adjust an off-by-one function mask for older HIDs.
- non-AMD systems use the standard UUID and may also use Microsoft’s UUID, with overlap logging if both expose the same functions.

If the FADT advertises Low Power S0 and no explicit suspend mode was chosen, the code switches the default suspend mode to `PM_SUSPEND_TO_IDLE`. It also marks the EC GPE as wake-capable on these systems.

The actual s2idle path does this:
1. `begin`: optionally fetch and cache device constraints.
2. `prepare_late`: optionally check constraints, send screen-off and entry `_DSM` notifications, then run registered device `prepare()` callbacks.
3. `check`: run registered device `check()` callbacks during the idle loop.
4. `restore_early`: run registered device `restore()` callbacks, send exit/display-on/screen-on notifications in vendor-specific order.

## Dependencies
- ACPI scan and `_DSM` evaluation helpers.
- Suspend core `platform_s2idle_ops`.
- DMI and CPU vendor detection for AMD-specific handling.
- ACPI EC wake integration.

## Integration Points
- The suspend core calls the installed `platform_s2idle_ops`.
- Other drivers integrate through exported `acpi_register_lps0_dev()` callbacks.
- Platform firmware behavior is influenced by `_DSM` transition notifications such as screen off/on, entry/exit, and Modern Standby entry/exit.

## Risks
- Firmware protocol differences are substantial: AMD, Microsoft, and generic UUIDs all have separate function numbering and semantics.
- Constraint parsing is heuristic and tolerant of incomplete packages; bad firmware can silently reduce coverage.
- Global state like `lps0_device_handle` assumes one relevant LPS0 control device.

## Test/Build Signals
- Entire file is gated by `CONFIG_SUSPEND`.
- Runtime validation is primarily suspend/resume behavior on LPS0-capable systems, boot logs for `_DSM` function masks, and optional constraint/debug logging when `check_lps0_constraints` or PM debug messages are enabled.
