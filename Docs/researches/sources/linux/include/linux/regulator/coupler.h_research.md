# Research: sources/linux/include/linux/regulator/coupler.h

## Purpose
This header defines the regulator coupler interface, allowing platforms to customize voltage balancing among regulators that must move together or maintain a maximum spread.

## Important APIs/Data Structures
`struct regulator_coupler` contains list linkage and callbacks `attach_regulator()`, `detach_regulator()`, and `balance_voltage()`. APIs include `regulator_coupler_register()`, `regulator_check_consumers()`, `regulator_check_voltage()`, `regulator_get_voltage_rdev()`, `regulator_set_voltage_rdev()`, and `regulator_do_balance_voltage()`.

## Control Flow
A coupler registers with the regulator core. When coupled regulators are created, the core asks couplers whether they attach. During voltage changes, the core invokes the coupler's balance callback under consumer locks, or uses a generic balancer if the callback is absent.

## Dependencies
The header depends on errno values, generic types, suspend state types, and regulator core internals. Stub functions return success or `-EINVAL` when `CONFIG_REGULATOR` is disabled.

## Integration Points
It integrates with `struct coupling_desc` in `regulator_dev`, machine constraints such as `max_spread`, and regulator voltage-setting paths that must coordinate multiple rails.

## Risks
Balancing callbacks run while coupled regulator locks are held, so they must avoid deadlock and must validate consumer voltage ranges before changing hardware. Disabled-framework stubs can compile code but provide no real balancing.

## Test/Build Signals
Build signals include regulator enabled/disabled configurations. Runtime signals include coupled-rail voltage transition tests, max-spread enforcement, lockdep coverage for nested regulator locks, and suspend-state balancing behavior.
