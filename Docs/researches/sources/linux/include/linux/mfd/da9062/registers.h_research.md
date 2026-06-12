# Research: sources/linux/include/linux/mfd/da9062/registers.h

## Purpose
This header defines the DA9062/DA9061 register map and bitfields, including identity constants, paged I2C addressing, system/event/IRQ registers, GPIO, buck/LDO, RTC, sequencer, configuration, trim, GP ID, and device identification registers.

## Important APIs/data structures
- Identity macros define PMIC device ID and variant codes for DA9061/DA9062.
- Register macros use `DA9062AA_` prefixes for status, fault, event, IRQ masks, controls, GPIO, regulator controls/config/voltage set A/B, RTC count/alarm/seconds, sequencer, reset, current limits, backup battery, interface/config/trim, GP ID, device ID, variant ID, customer ID, and config ID.
- Bitfield macros provide shift/mask pairs for page control, status, fault log, event and mask bits, controls, power-down disable, GPIO input/output/mode/wakeup, and more.

## Control flow
There is no executable flow. DA9061/DA9062 core and child drivers use these macros with regmap operations to program PMIC state and decode events. Page selection is controlled through page-register fields and the `DA9062_I2C_PAGE_SEL_SHIFT` constant.

## Dependencies
The header uses `BIT()` in mask definitions but does not include bitops directly, relying on includers such as `core.h`/driver files. It is tied to regmap configuration that supports the DA9062 paged register layout.

## Integration points
IRQ code uses event and mask registers. Regulator code uses buck/LDO controls, current limits, voltage A/B registers, and DVC fields. RTC uses count/alarm registers. GPIO and onkey drivers use GPIO/status/control fields. Core identity matching uses device and variant registers.

## Risks
Paged register addressing makes wrong page selection a high-risk bug. DA9061 and DA9062 share many definitions but not all features; child drivers must check chip type before using DA9062-only alarm/tick or regulator resources. Bitfield macros require proper shift/mask pairing by callers.

## Test/build signals
Compile DA9061/DA9062 core and children. Runtime signals include device/variant ID reads, regmap range/page validation, interrupt mask/event handling, regulator voltage/mode programming, RTC count/alarm operation, GPIO input/output behavior, and reset/watchdog controls.
