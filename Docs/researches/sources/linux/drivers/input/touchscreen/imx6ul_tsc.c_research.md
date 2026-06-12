# Research: sources/linux/drivers/input/touchscreen/imx6ul_tsc.c

## Purpose
`imx6ul_tsc.c` is a platform driver for the Freescale/NXP i.MX6UL resistive touchscreen controller. It configures the TSC and ADC blocks, calibrates the ADC, handles measurement interrupts, and reports single-touch coordinates.

## Important APIs/Data Structures
`struct imx6ul_tsc` stores device/input pointers, TSC and ADC register bases, clocks, XNUR GPIO, timing/filter configuration, and an ADC calibration completion. Important functions include `imx6ul_tsc_probe()`, `imx6ul_tsc_start()`, `imx6ul_tsc_stop()`, `imx6ul_adc_init()`, `imx6ul_tsc_set()`, `tsc_irq_fn()`, and `adc_irq_fn()`.

## Control Flow
Probe allocates input/state, gets XNUR GPIO, maps TSC and ADC resources, obtains clocks, requests TSC and ADC IRQs, reads timing/filter properties, validates average sample count, computes debounce setting, registers input, and stores platform data. Input open enables ADC/TSC clocks, calibrates ADC with completion from the ADC IRQ, configures channel mapping, and starts sense detection. TSC IRQ clears status, restarts sense, reads measured X/Y on measurement signal, checks detect mode and XNUR GPIO to decide touch-up/down, reports coordinates or release, and syncs. Close disables controller and clocks.

## Dependencies
It depends on platform resources, MMIO, clocks, GPIO descriptors, OF properties, completions, threaded IRQ for TSC, normal IRQ for ADC, and input core.

## Integration Points
The OF match compatible is `fsl,imx6ul-tsc`. Device-tree properties include `measure-delay-time`, `pre-charge-time`, `touchscreen-average-samples`, and `debounce-delay-us`. The input device is BUS_HOST.

## Risks
ADC calibration can time out or fail. Timing and debounce properties materially affect contact stability. The code contains a hardware-channel remap workaround, so changes require hardware validation. Runtime power follows input open/close and suspend/resume only restarts if input is enabled.

## Test/Build Signals
`module_platform_driver()` and OF device table are build signals. Runtime logs cover resource/clock/GPIO/IRQ failures, ADC calibration timeout/failure, invalid average sample counts, and input registration failure.
