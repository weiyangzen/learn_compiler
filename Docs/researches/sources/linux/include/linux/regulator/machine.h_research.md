# Research: sources/linux/include/linux/regulator/machine.h

## Purpose
This header defines board and machine-level regulator initialization data and constraints. It tells the regulator core what operations consumers may perform and what voltage, current, suspend, notification, and safety limits apply on a specific platform.

## Important APIs/Data Structures
Constraint flags include `REGULATOR_CHANGE_VOLTAGE`, `CURRENT`, `MODE`, `STATUS`, `DRMS`, and `BYPASS`. Suspend operation constants include `DO_NOTHING_IN_SUSPEND`, `DISABLE_IN_SUSPEND`, and `ENABLE_IN_SUSPEND`. Types include `enum regulator_active_discharge`, `struct regulator_state`, `struct notification_limit`, `struct regulation_constraints`, `struct regulator_consumer_supply`, and `struct regulator_init_data`. Helper APIs include `regulator_has_full_constraints()`, `regulator_suspend_prepare()`, and `regulator_suspend_finish()`.

## Control Flow
Platform code or firmware parsing populates `regulator_init_data` with constraints, consumer supply mappings, parent supply name, and driver data. The regulator core applies constraints at registration and uses them to validate consumer requests, initial voltage application, suspend-state programming, and notification thresholds.

## Dependencies
The header depends on the regulator consumer API and suspend state types. It also references `struct regulator` and uses `CONFIG_REGULATOR` to stub `regulator_has_full_constraints()`.

## Integration Points
It integrates board files, platform data, Device Tree parsing, regulator provider registration, and consumers that request supplies by name. Device-specific platform-data headers in this group commonly embed pointers to `struct regulator_init_data`.

## Risks
Wrong constraints can make regulators unusable, allow unsafe voltage changes, or disable critical rails. `always_on`, `boot_on`, `system_critical`, and protection/detection flags directly affect platform safety. Consumer supply names must match driver requests.

## Test/Build Signals
Build signals include board/platform data users and OF parsers compiling. Runtime signals include constraint validation errors, full-constraints warnings, suspend-state rail programming, initial voltage application, and notification threshold behavior.
