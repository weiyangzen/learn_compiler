# Research: sources/linux/drivers/iio/adc/vf610_adc.c

## Purpose

This file implements the IIO ADC driver for Freescale/NXP VF610 and i.MX6SX ADC hardware. It exposes voltage input channels and, for the VF610 channel set, an internal temperature channel through direct IIO reads and a triggered buffer path.

## Important APIs/Data Structures

- `struct vf610_adc` holds MMIO registers, clock, regulator, mutex, completion, cached conversion value, feature settings, and the single-channel scan buffer.
- `struct vf610_adc_feature` tracks clock source, voltage reference, conversion mode, resolution, sample-rate index, long sample time, calibration state, and overwrite behavior.
- `vf610_adc_iio_channels[]` declares 16 voltage channels, one temperature channel, and a timestamp; `imx6sx_chip_info` limits exposed channels to four.
- `vf610_adc_iio_info` wires IIO `.read_raw`, `.write_raw`, debugfs register access, and sampling frequency attributes.

## Control Flow

Probe maps the ADC registers, requests the IRQ, enables the ADC clock and `vref` regulator, reads firmware timing properties, initializes feature defaults, calibrates hardware, installs a triggered buffer, and registers the IIO device. Direct raw reads claim direct mode, program `HC0` for the requested channel, wait on `completion`, then return either raw voltage codes or processed temperature millidegrees. Buffered operation enables continuous conversion on a one-hot scan channel; the ISR pushes the sampled code with a timestamp. Suspend disables conversions, clock, and regulator; resume re-enables power and reinitializes hardware.

## Dependencies

The driver depends on platform device resources, MMIO accessors, IRQs, clocks, regulators, completions, mutexes, firmware properties, and IIO core triggered-buffer helpers.

## Integration Points

Device tree compatibles are `fsl,imx6sx-adc` and `fsl,vf610-adc`. Userspace integrates through IIO raw, scale, processed temperature, sampling frequency, conversion-mode enum ext-info, buffer, and debugfs register interfaces.

## Risks

Conversion state is shared by direct and buffered paths, so direct reads correctly reject while buffers are active. Sample-rate programming changes hardware averaging without holding the main mutex. Temperature conversion uses fixed typical constants and the 3.3 V calibration value. Firmware-provided max ADCK rates and sample-time values directly affect clock dividers and exposed sample frequencies.

## Test/Build Signals

Build coverage comes from `module_platform_driver(vf610_adc_driver)` and the OF match table. Runtime signals include successful regulator/clock enable, IRQ completion on direct reads, nonempty `sampling_frequency_available`, valid buffer samples for one active channel, and clean suspend/resume.
