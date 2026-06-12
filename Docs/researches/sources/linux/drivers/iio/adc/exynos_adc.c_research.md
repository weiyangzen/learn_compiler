# Research: sources/linux/drivers/iio/adc/exynos_adc.c

## Purpose
This driver supports Samsung S3C, S5PV210, Exynos v1/v2, Exynos3250, Exynos4212/4412, and Exynos7 ADC blocks through one IIO direct-mode platform driver. It provides raw voltage conversions and regulator-derived scale for SoC ADC channels.

## Important APIs and Data Structures
`struct exynos_adc` holds variant data, MMIO registers, PMU syscon regmap, clocks, IRQ, regulator, completion, result value, and conversion mutex. `struct exynos_adc_data` abstracts per-SoC channel count, masks, required clocks, ADC PHY control, and callbacks for init, exit, IRQ clear, and conversion start. `exynos_adc_iio_channels` provides up to ten voltage channels.

## Control Flow
Probe selects variant data from `exynos_adc_match`, maps registers, obtains optional PMU syscon for ADC PHY control, requests the IRQ, enables the regulator and clocks, registers IIO, initializes hardware, and populates child nodes under the IIO device. Raw reads lock the ADC, reinitialize completion, call the variant `start_conv()` callback, and wait up to `EXYNOS_ADC_TIMEOUT` for the ISR. `exynos_adc_isr()` reads the conversion result from the data register, masks it to variant resolution, clears the IRQ with the variant callback, and completes the waiter. Suspend and resume exit and reinitialize hardware around clock/regulator state.

## Dependencies
The driver uses platform resources, `clk`, regulator, interrupt, completion, mutex, OF matching, syscon regmap for some variants, and `of_platform_populate()` for child devices.

## Integration Points
Compatible strings include `samsung,s3c6410-adc`, `samsung,s5pv210-adc`, `samsung,exynos4212-adc`, `samsung,exynos-adc-v1`, `samsung,exynos-adc-v2`, `samsung,exynos3250-adc`, and `samsung,exynos7-adc`. IIO debugfs register access is read-only. Child OF population integrates touchscreen or other ADC children below the ADC node.

## Risks
Variant callback correctness is critical because v1, v2, and S3C paths use different mux and interrupt registers. Timeout recovery reinitializes hardware while holding the conversion lock. Resume enables clocks but does not call clock prepare again, relying on clocks staying prepared across suspend. PMU syscon phandles are required for variants with `needs_adc_phy`.

## Test and Build Signals
Build coverage requires IIO, platform, regulator, clock, regmap, syscon, OF, and interrupt support. Runtime validation includes probe success for each compatible, raw conversion completion through IRQ, correct scale from `vdd`, suspend/resume recovery, and absence of "Conversion timed out! Resetting" messages.
