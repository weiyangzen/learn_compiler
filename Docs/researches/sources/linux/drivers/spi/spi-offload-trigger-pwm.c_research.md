# Research: sources/linux/drivers/spi/spi-offload-trigger-pwm.c

## Purpose

This file implements a generic PWM-backed trigger provider for SPI offload. It exposes a periodic trigger source where requested frequency and offset are converted into a PWM waveform, with a fixed 50 percent duty cycle.

## Important APIs/data structures

- `struct spi_offload_trigger_pwm_state` stores the provider device and acquired `struct pwm_device`.
- `spi_offload_trigger_pwm_match()` accepts `SPI_OFFLOAD_TRIGGER_PERIODIC` with no trigger-source arguments.
- `spi_offload_trigger_pwm_validate()` rounds requested trigger frequency and offset through `pwm_round_waveform_might_sleep()` and writes adjusted values back into the offload config.
- `spi_offload_trigger_pwm_enable()` programs the PWM waveform with `pwm_set_waveform_might_sleep()`.
- `spi_offload_trigger_pwm_disable()` reads the current waveform and sets duty length to zero.
- `spi_offload_trigger_pwm_probe()` acquires the PWM, initializes it enabled with zero duty, registers cleanup, and registers the offload trigger.

## Control flow

Probe allocates state, stores it as trigger private data, gets the unnamed PWM, initializes a zero-duty enabled state to make the trigger inactive but ready, registers a devm cleanup action that disables the PWM, then registers the trigger provider. Consumers later obtain this trigger through the offload core. Validation rejects non-periodic configs and zero frequency, computes period in nanoseconds, applies 50 percent duty and requested offset, asks the PWM core to round to supported hardware values, and updates the config. Enable repeats the period/duty/offset calculation and applies the waveform. Disable preserves the period/offset but sets duty to zero.

## Dependencies

The driver depends on the SPI offload provider/type APIs, PWM waveform APIs, platform-driver and OF matching, firmware-node registration, `NSEC_PER_SEC`, and managed device resources. It assumes the PWM provider supports the waveform helpers used here.

## Integration points

OF compatible `"pwm-trigger"` binds the platform driver. `devm_spi_offload_trigger_register()` publishes the trigger using the platform device firmware node, allowing SPI offload consumers to reference it through firmware trigger-source links. The SPI offload core calls the local ops under its trigger lock.

## Risks

Frequency conversion uses nanosecond period rounding, so high requested frequencies can lose precision or be rounded by the PWM provider. Duty cycle is fixed at 50 percent, which may not suit all trigger consumers. Disable logs but cannot propagate failures from `pwm_get_waveform_might_sleep()` or `pwm_set_waveform_might_sleep()`. A zero-frequency config is rejected both during validation and enable.

## Test/build signals

Build signals include `module_platform_driver(spi_offload_trigger_pwm_driver)`, `MODULE_DEVICE_TABLE(of, spi_offload_trigger_pwm_of_match_table)`, and module metadata. Probe-time signals include PWM acquisition, initial `pwm_apply_might_sleep()`, managed cleanup registration, and trigger registration. Runtime signals include validation return values from PWM rounding and enable/disable error logs.
