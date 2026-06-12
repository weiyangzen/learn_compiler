# Research: sources/linux/drivers/pwm/pwm-rcar.c

## Purpose
This driver supports the Renesas R-Car PWM timer as a single-channel Linux PWM chip. It programs clock division, cycle, and phase registers to generate a normal-polarity PWM, with the documented limitation that hardware cannot generate a true 0% duty cycle.

## Important APIs and Data Structures
`struct rcar_pwm_chip` holds the MMIO base and PWM clock. Register helpers `rcar_pwm_read()`, `rcar_pwm_write()`, and `rcar_pwm_update()` encapsulate register access. The key PWM callbacks are `request`, `free`, and `apply` in `rcar_pwm_ops`; runtime PM is acquired per requested PWM.

## Control Flow
Probe maps registers, gets the clock, enables runtime PM, registers one PWM, and disables runtime PM on registration failure or remove. Apply rejects inverted polarity, disables immediately when requested, otherwise computes the required clock division with `rcar_pwm_get_clock_division()`, sets `SYNC`, writes cycle and phase through `rcar_pwm_set_counter()`, writes clock control, clears `SYNC`, and enables the output.

## Dependencies
The driver depends on MMIO access, common clock APIs, runtime PM, the PWM core, and OF platform matching. It uses bitfield helpers and 64-bit math to convert nanosecond period/duty values to hardware counter fields.

## Integration Points
The OF compatible is `renesas,pwm-rcar`; the module alias is `platform:pwm-rcar`. PWM consumers interact only with the generic PWM API, while power management is tied to `pm_runtime_get_sync()` on request and `pm_runtime_put()` on free.

## Risks
Cycle or phase values of zero are prohibited, so very small period or duty requests fail with `-EINVAL`. The clock division calculation can return `-ERANGE` for periods outside hardware limits. There is no `.get_state()`, so initial hardware state is not exported through this driver.

## Test and Build Signals
Useful build signals are successful compilation with clock, PM runtime, OF, and PWM support. Runtime validation should check probe registration, successful `pm_runtime` transitions during request/free, and expected failures for 0% duty or inverted polarity.
