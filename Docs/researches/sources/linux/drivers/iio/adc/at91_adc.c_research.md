# Research: sources/linux/drivers/iio/adc/at91_adc.c

## Purpose

This file implements the older Atmel AT91 ADC IIO driver for AT91SAM9260, AT91SAM9RL, AT91SAM9G45, AT91SAM9X5, and SAMA5D3-compatible ADC blocks. It exposes ADC voltage channels in IIO direct mode, supports IIO triggered buffers for non-touchscreen configurations, and optionally registers a Linux input touchscreen device for 4-wire or 5-wire resistive touch support depending on SoC capability.

## Important APIs/Data Structures

The driver registers a `platform_driver` named `at91_adc` with OF matches for several Atmel compatibles. IIO-facing callbacks are `at91_adc_read_raw` and trigger/buffer setup through `iio_triggered_buffer_setup`. Touchscreen integration uses `input_allocate_device`, `input_register_device`, and input event reporting for `ABS_X`, `ABS_Y`, `ABS_PRESSURE`, and `BTN_TOUCH`.

`struct at91_adc_state` is the main private state and holds clocks, MMIO base, IRQ, conversion waitqueue, channel mask, trigger list, voltage reference, resolution, touchscreen state, and locking. `struct at91_adc_caps` describes each SoC's feature set, including touchscreen support, register layout, channel count, resolution, startup calculation, trigger table, and touchscreen filter/sensitivity. `struct at91_adc_reg_desc` abstracts register offsets and bit masks across SoC generations.

Channel descriptors are built dynamically from `atmel,adc-channels-used` after reserving channels consumed by the touchscreen. Trigger descriptors in `struct at91_adc_trigger` define named IIO triggers and the register value needed to enable them.

## Control Flow

Probe reads DT properties for channel mask, sleep mode, startup time, optional sample-hold time, reference voltage, optional low-resolution mode, optional touchscreen wire count, and optional touchscreen pressure threshold. It resets the ADC, disables all IRQs, requests the proper interrupt handler for TSMR-capable or older touchscreen hardware, enables the master and ADC clocks, computes prescaler/startup/sample-hold register values, initializes channels, then either initializes IIO buffers/triggers or registers/configures the touchscreen input device.

Direct raw reads lock the driver, enable the requested channel, enable its EOC interrupt, start conversion, wait up to 1000 ms for the IRQ path to store `last_value`, then disables the channel and interrupt. Scale reports `vref_mv / 2^realbits` through `IIO_VAL_FRACTIONAL_LOG2`.

Buffered operation allocates named triggers from each SoC capability table. Enabling a trigger allocates the scan buffer, programs the trigger register, enables active channels, and enables data-ready interrupts. The trigger handler copies active channel data registers into the buffer, pushes a timestamped sample, acknowledges `LCDR`, and re-enables the ADC IRQ.

Touchscreen IRQ control flow differs by hardware generation. Older AT91RL paths toggle pen/NOPEN interrupts and sample channels 0-3 with a discarded first sample. TSMR-capable paths use pen, no-pen, and X/Y/pressure-ready IRQs; ready samples are converted into input events by `at91_ts_sample`.

## Dependencies

The driver depends on platform/OF probing, MMIO registers, two clocks (`adc_clk` and `adc_op_clk`), IRQ delivery, IIO core and triggered buffer support, and optionally the input subsystem for touchscreens. It uses pinctrl sleep/default selection during system suspend and resume.

Board integration is DT-driven and requires properties such as `atmel,adc-channels-used`, `atmel,adc-startup-time`, and `atmel,adc-vref`. Touchscreen operation requires `atmel,adc-ts-wires` and, on TSMR hardware, a pressure threshold.

## Integration Points

The IIO device exposes voltage channels and a timestamp channel for buffered capture when touchscreen mode is disabled. It registers multiple IIO triggers with names derived from device name, IIO device id, and trigger capability (`timer-counter-*`, `external`, `external-rising`, `continuous`, etc.). When touchscreen mode is configured, the ADC channels used for touch are removed from the IIO ADC channel mask and an input device is registered instead.

Power management hooks disable the main clock and select pinctrl sleep state on suspend, then re-enable the clock and restore default pins on resume. Removal unregisters IIO and either buffer/trigger resources or the touchscreen input device.

## Risks

The driver multiplexes ADC and touchscreen roles through shared hardware channels; incorrect DT touchscreen settings or channel masks can hide channels or conflict with the input device. Trigger setup is disabled when touchscreen is active because the touchscreen uses the trigger register for periodic sampling. The direct-read path relies on interrupt completion and a single shared `st->chnb`, so locking is essential.

Several timing values are derived from board-provided startup/sample-hold/reference properties; bad DT values can lead to invalid prescalers or unreliable samples. Touchscreen pressure and scale calculations divide by hardware-provided scale values and include explicit zero checks, indicating hardware noise and invalid samples are expected failure modes.

## Test/Build Signals

Build coverage should include IIO triggered buffers, input support, OF, clocks, and pinctrl PM. Runtime test signals include successful probe with expected resolution, raw reads timing out only on absent hardware, scale matching `atmel,adc-vref`, trigger registration only when touchscreen is disabled, buffer capture with hardware/software triggers, and touchscreen open/close generating correct pen IRQ enable/disable behavior. DT tests should cover all compatible capability tables and both touchscreen and non-touchscreen configurations.
