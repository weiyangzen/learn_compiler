# Research: sources/linux/include/linux/regulator/fixed.h

## Purpose
This header defines platform data and helpers for fixed-voltage regulators, including always-on dummy fixed regulator registration.

## Important APIs/Data Structures
`struct fixed_voltage_config` contains supply name, input supply, fixed microvolts, startup and off/on delays, boot-enabled flag, and init data. `regulator_register_always_on()` conditionally registers an always-on platform device when regulators are enabled. `regulator_register_fixed()` wraps it with the `"fixed-dummy"` name.

## Control Flow
Platform code fills a fixed-voltage config or calls the helper to create an always-on fixed regulator. When `CONFIG_REGULATOR` is disabled, the helper returns `NULL`.

## Dependencies
The header forward-declares `struct regulator_init_data` and `struct regulator_consumer_supply`, and conditionally references `struct platform_device` through the helper prototype.

## Integration Points
It integrates board-level fixed supplies with the regulator core and provides a simple path for dummy always-on rails used by consumers.

## Risks
Fixed voltages must match hardware because consumers cannot request alternate values. The disabled-framework stub returning `NULL` must be handled by callers.

## Test/Build Signals
Build signals include fixed regulator users with regulator enabled and disabled. Runtime signals include fixed rail registration, consumer lookup, and startup/off-on delay handling.
