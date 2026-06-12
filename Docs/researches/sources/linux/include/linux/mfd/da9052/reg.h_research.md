# Research: sources/linux/include/linux/mfd/da9052/reg.h

## Purpose
This header is the DA9052 PMIC register and bitfield map. It names page, status, event, IRQ mask, control, GPIO, sequencer, regulator, charger, LED, ADC, touchscreen, and RTC registers and their bit masks.

## Important APIs/data structures
- Register macros map page 0/1, status/event/fault/IRQ mask/control, GPIO pairs, power sequencer IDs/status/timers, buck/LDO/supply controls, charger/battery, LED boost/current/dimming, ADC result/control/thresholds, touchscreen coordinate registers, and RTC count/alarm/seconds registers.
- Bitfield macros define page control, status/event bits, IRQ mask bits, fault-log flags, control bits, interface configuration, reset timing, GPIO mode/type/pin fields, sequencer fields, regulator enable/config/voltage fields, charger limits, ADC mux/control/result fields, touchscreen result packing, and RTC fields.
- `DA9052_PARK_REGISTER` identifies a safe/status register for bus parking.

## Control flow
There are no functions. DA9052 core and child drivers combine these register addresses and masks with the regmap helpers from `da9052.h` to configure hardware and decode events/results.

## Dependencies
The header is macro-only and has no direct includes. It is included by `da9052.h` and consumed by regulator, charger, LED, ADC/HWMON, touchscreen, RTC, GPIO, and IRQ code.

## Integration points
Regulator drivers use buck/LDO/supply masks. Charger and battery code use charger/input/batchg fields. LED drivers use boost and LED current/dim masks. ADC/HWMON/touchscreen users use mux/result bit packing. RTC code uses count/alarm masks. IRQ code uses event and mask register definitions.

## Risks
Some comments and symbol spellings contain typos such as `EALRAM`, but the macro names are ABI for in-tree users. Several bit masks are full-register `0xFF` values, leaving range checking to callers. Page and register addressing must match the regmap configuration; crossing page boundaries incorrectly can target the wrong hardware register.

## Test/build signals
Compile all DA9052 child drivers. Runtime signals include correct event clear/mask behavior, regulator voltage/mode programming, ADC conversion decoding, touchscreen coordinate packing, RTC read/alarm programming, and no regmap access outside page-defined ranges.
