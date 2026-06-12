# Research: sources/linux/include/linux/mfd/da9055/reg.h

## Purpose
This header defines the DA9055 PMIC register map and bitfield constants for system control, events, GPIO, regulators, ADC, RTC, OTP, configuration, monitor, and general-purpose registers.

## Important APIs/data structures
- Register macros cover page/status/fault/event/IRQ masks, controls, power-down disable, GPIO controls/modes, buck and LDO controls, ADC controls/results, sequencer/32 kHz/reset, voltage set A/B registers, ADC thresholds, OTP, RTC count/alarm/seconds, trim/configuration, monitor registers, and GP ID registers.
- `DA9055_MAX_REGISTER_CNT` bounds the register map at `DA9055_REG_GP_ID_19`.
- Bitfield macros encode event/status/mask bits, control flags, GPIO pin/type/write-enable fields, regulator enable/GPI/pulldown/selector/config fields, ADC mux and scaling constants, reset timing scales, current limits, regulator voltage bases/increments/steps, RTC fields, trim units, config options, and monitor indices.

## Control flow
No functions are defined. DA9055 core and child drivers apply these register and mask definitions through the regmap helpers in `core.h`.

## Dependencies
The header is macro-only. It is consumed by DA9055 regulator, RTC, HWMON/ADC, GPIO, IRQ, and core code.

## Integration points
Regulator code uses voltage ranges, A/B set selectors, mode bits, current limits, and GPIO control masks. HWMON/ADC uses mux, result, and voltage-scaling constants. RTC uses count/alarm fields and year base. IRQ handling uses event and mask registers. Core code uses max register count and config/fault fields.

## Risks
There are misspelled public macros such as `DA9055_VBMEM_SEL_SHIT` and `DA9055_REGUALTOR_SET_*`; consumers must use the existing spellings or provide compatibility wrappers. Some selector values, such as `DA9055_VLDO_SEL_VLDO_B`, are unshifted while related masks are shifted, so caller code must follow local conventions carefully. Scaling constants must stay synchronized with regulator/HWMON conversion code.

## Test/build signals
Compile DA9055 core and child drivers. Runtime checks should cover max-register regmap bounds, regulator voltage list/set operations, GPIO-controlled regulator set switching, ADC conversion scaling, RTC alarm/tick operation, and interrupt masking/clearing.
