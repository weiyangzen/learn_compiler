# Research: sources/linux/drivers/pwm/pwm-hibvt.c

## Purpose
Platform PWM driver for HiSilicon BVT SoCs. It exposes 2, 4, or 8 channels depending on compatible data and programs per-channel period, duty, polarity, keep, and enable registers.

## Important APIs/Data Structures
- `struct hibvt_pwm_chip` stores the MMIO base, clock, reset control, and SoC data.
- `struct hibvt_pwm_soc` supplies `num_pwms` and `quirk_force_enable`.
- Helpers `hibvt_pwm_set_bits()`, `hibvt_pwm_config()`, `hibvt_pwm_enable()`, and `hibvt_pwm_disable()` manipulate per-channel register windows.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe allocates the PWM chip, gets and enables the clock, maps MMIO, obtains exclusive reset, asserts/deasserts reset with a 30 ms delay, registers the chip, and sets `PWM_KEEP` for each channel. Apply changes polarity first, recalculates period/duty when timing changes, optionally re-enables on SoCs needing the force-enable quirk, then toggles enable if requested. Remove unregisters, resets the block, and disables the clock.

## Dependencies
Depends on OF match data, common clocks, reset controller, MMIO accessors, and platform resources.

## Integration Points
OF compatibles include `hisilicon,hi3516cv300-pwm`, `hisilicon,hi3519v100-pwm`, `hisilicon,hi3559v100-shub-pwm`, and `hisilicon,hi3559v100-pwm`. Consumers bind through the PWM core.

## Risks
Timing math uses MHz conversion (`clk_get_rate()/1000000`) and integer scaling, so very low clocks can divide by zero and precision is coarse. No explicit serialization protects read-modify-write register updates. Period/duty changes take effect without documented glitch avoidance. The reset sequence in remove may disturb firmware state.

## Test/Build Signals
Build with HiSilicon PWM and reset/clock framework support. Runtime tests should exercise all compatibles, enable quirk behavior, get_state conversion accuracy, polarity transitions, and clock/reset error paths.
