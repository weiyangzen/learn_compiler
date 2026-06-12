# Research: sources/linux/drivers/pwm/pwm-twl.c

## Purpose
This driver exposes the generic PWM outputs of TWL4030 and TWL6030 PMICs. It controls PWM timing registers, TWL4030 pin mux selection, and TWL4030/TWL6030 enable/disable sequencing.

## Important APIs and Data Structures
`struct twl_pwm_chip` holds a mutex, cached TWL6030 `TOGGLE3` state, and saved TWL4030 PWM mux bits. `twl_pwm_config()` is shared and maps duty/period ratio to the TWL 7-bit off-cycle encoding. Separate ops tables provide TWL4030 request/free/apply and TWL6030 apply.

## Control Flow
Probe allocates two PWM channels, chooses ops using `twl_class_is_4030()`, initializes the mutex, and registers the chip. TWL4030 request saves and changes PMBR1 mux bits to route PWM to pins; free restores them. Apply rejects non-normal polarity, configures duty bytes, and enables or disables using either TWL4030 GPBR1 clock/output bits or TWL6030 TOGGLE3 reset/set/enable sequencing.

## Dependencies
The driver depends on TWL MFD I2C helpers, mutex serialization, platform probing, optional OF matching, and the PWM core. It does not use clocks or runtime PM directly because the PMIC register interface abstracts hardware access.

## Integration Points
OF compatibles are `ti,twl4030-pwm` and `ti,twl6030-pwm`; the platform name is `twl-pwm`. TWL4030 GPIO6/GPIO7 mux fields are restored on PWM free to avoid permanently stealing pins.

## Risks
There is no `.get_state()`, so initial register state is not reported. The period is not truly programmable; requested period only scales duty encoding. The off-time encoding cannot represent some edge cases directly, so 0% and maximum duty are remapped according to hardware rules.

## Test and Build Signals
Validation should cover TWL4030 request/free mux restoration, TWL6030 cached toggle state under concurrent channel operations, duty remapping edge cases, and I2C error propagation. Build requires TWL MFD and PWM core support.
