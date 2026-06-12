# Research: sources/linux/include/linux/mfd/ti-lmu.h

## Purpose
This header defines the shared TI LMU device object, chip IDs, current limits, regulator IDs, GPIOs, and notifier event contract.

## Important APIs and Data Structures
The dominant symbol family is `LM3631_LDO` across 87 lines. Representative macros/constants: `LMU_EVENT_MONITOR_DONE`. Enums and enum-style groups: `ti_lmu_id`, `ti_lmu_max_current`, `lm363x_regulator_id`. Representative enum values: `LM3631`, `LM3632`, `LM3633`, `LM3695`, `LM36274`, `LMU_MAX_ID`, `LM3631_BOOST`, `LM3631_LDO_CONT`, `LM3631_LDO_OREF`, `LM3631_LDO_POS`, `LM3631_LDO_NEG`, `LM3632_BOOST`, and 5 more. Defined structs: `ti_lmu`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/gpio.h`, `linux/notifier.h`, `linux/regmap.h`, `linux/gpio/consumer.h`. It references kernel-facing types such as `device`, `regmap`, `gpio_desc`, `blocking_notifier_head`.

## Integration Points
Integration points include LED/backlight, regulator, flash, fault-monitor, GPIO, notifier, and regmap users that share a TI LMU parent.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
