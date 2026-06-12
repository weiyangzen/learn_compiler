# Research: sources/linux/drivers/regulator/dbx500-prcmu.h

## Purpose

`dbx500-prcmu.h` is the shared private header for UX500/DB8500 PRCMU regulator files. It defines the common regulator-info structure and declares active-power-state and optional debug helper APIs.

## Important APIs and Data Structures

- `struct dbx500_regulator_info` contains a `regulator_desc`, software enable state, EPOD ID, RAM-retention flag, and active-power-state exclusion flag.
- `power_state_active_enable()` and `power_state_active_disable()` are exported to PRCMU regulator users inside this directory.
- `ux500_regulator_debug_init()` and `ux500_regulator_debug_exit()` are declared for debug builds and provided as inline no-op stubs otherwise.

## Control Flow

The header has no runtime control flow, but its `CONFIG_REGULATOR_DEBUG` conditional controls whether callers link to real debugfs helpers or inline stubs.

## Dependencies

- Includes `linux/platform_device.h`.
- Relies on `struct regulator_desc` being available through includer context or prior headers.
- Used by `db8500-prcmu.c` and `dbx500-prcmu.c`.

## Integration Points

- Defines the data contract between the DB8500 descriptor table and the common debug/count helper.
- Lets the DB8500 driver call debug init/exit without preprocessor conditionals.
- Carries EPOD metadata consumed by PRCMU switch operations.

## Risks

- The structure mixes descriptor metadata and mutable runtime state; shared static instances must not be treated as immutable.
- Debug stubs hide debugfs absence from callers; tests must build both configurations.
- EPOD IDs and flags have no type-level validation in this header.

## Test and Build Signals

- Compile both debug and non-debug configurations.
- Verify `db8500-prcmu.c` can include this header and register all descriptors.
- Static analysis should check that any `dbx500_regulator_info` arrays initialize EPOD fields only for switch regulators.
