# Research: sources/linux/include/linux/mfd/da9055/pdata.h

## Purpose
This header defines DA9055 platform data used by board-file style integrations for initialization, IRQ/GPIO numbering, regulators, RTC reset behavior, and regulator GPIO mode controls.

## Important APIs/data structures
- `DA9055_MAX_REGULATORS` defines eight regulator slots.
- `enum gpio_select` names no GPIO, GPIO_1, and GPIO_2 selector values.
- `struct da9055_pdata` contains an init callback, IRQ base, GPIO base, regulator init-data array, `reset_enable`, and `reg_ren`/`reg_rsel` arrays that describe GPIO-controlled regulator enable and set A/B selection.

## Control flow
The DA9055 core consumes platform data during probe, optionally calls the board init callback, configures IRQ/GPIO bases, registers regulators with init data, enables RTC reset-mode behavior, and passes regulator GPIO control selectors to the regulator driver.

## Dependencies
The header forward-declares `struct da9055` but references `bool` and `struct regulator_init_data` without direct includes. It depends on regulator, GPIO, IRQ, RTC, and legacy platform-data support.

## Integration points
DA9055 core and regulator child drivers use this data to map board wiring for regulator mode/control pins. RTC code uses `reset_enable` semantics.

## Risks
`reg_ren` and `reg_rsel` are pointers, not fixed arrays; callers must ensure they point to arrays of the expected regulator count and lifetime. Missing direct includes can make this header order-sensitive. The comments specify `0` when unavailable, but the enum also encodes `NO_GPIO = 0`, so users must keep that convention.

## Test/build signals
Build DA9055 board-file users and regulator child code. Runtime signals include correct regulator init-data application, GPIO-controlled regulator mode transitions, reset-mode RTC behavior, and stable probe/remove with platform-data lifetimes.
