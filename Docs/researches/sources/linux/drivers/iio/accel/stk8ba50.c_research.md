# Research: sources/linux/drivers/iio/accel/stk8ba50.c

## Purpose

This file implements an I2C IIO driver for the Sensortek STK8BA50 three-axis accelerometer. It exposes 10-bit acceleration data, configurable range and sampling frequency, data-ready interrupt triggering, triggered-buffer capture, and sleep/resume power control.

## Important APIs/Data Structures

- Register definitions cover axis data, range, bandwidth/sample-rate selection, power mode, software reset, interrupt enable, and interrupt mapping.
- `stk8ba50_scale_table` maps range register values to micro-scale values; `stk8ba50_samp_freq_table` maps bandwidth register values to integer sample rates.
- `stk8ba50_channel_table` maps scan channel bits to axis output registers.
- `struct stk8ba50_data` stores the client, mutex, range index, sample-rate index, optional data-ready trigger, trigger state, and aligned scan buffer.
- `stk8ba50_info` exposes raw reads, writes, and static availability attributes.

## Control Flow

- Probe allocates the IIO device, resets the chip, initializes default range and sample-rate indexes, programs data-ready interrupt enable/mapping, optionally requests an IRQ and registers a trigger, sets up a triggered buffer, and registers the IIO device.
- Direct raw reads reject access while buffered capture is active, power the chip to normal mode, read the selected 16-bit word, shift/sign-extend the 10-bit value, then suspend the chip again.
- Scale writes validate the requested micro-scale and write `STK8BA50_REG_RANGE`; sampling-frequency writes validate the integer Hz value and write `STK8BA50_REG_BWSEL`.
- Trigger enable/disable writes `STK8BA50_REG_INTEN2`; IRQ polling calls `iio_trigger_poll()` only when the trigger is enabled.
- The trigger handler performs a six-byte bulk read for all-axis scans or per-axis word reads for sparse scans, then pushes samples with the poll timestamp.

## Dependencies

- Linux I2C SMBus APIs, IRQ support, PM sleep ops, ACPI match tables, and module infrastructure.
- IIO core, sysfs attributes, triggers, trigger consumers, and triggered-buffer support.

## Integration Points

- I2C ID `stk8ba50` and ACPI ID `STK8BA50` bind the driver.
- Userspace can use direct raw reads, shared scale/frequency controls, data-ready triggers, and timestamped buffers.
- Suspend/resume maps directly to sensor suspend/normal power modes.
- Interrupt lines are optional; the IIO device still registers without a hardware trigger when no IRQ is present.

## Risks

- The channel macro has a fragile-looking `info_mask_shared_by_type` initializer split; any edits should verify the generated channel masks.
- The scan buffer field is named `timetamp`, but its type and position still provide timestamp alignment; renaming would be ABI-neutral but requires care.
- Sparse buffer reads store raw word values without the direct-read shift/sign-extension path, so buffer consumers rely on scan metadata to interpret values.
- Probe programs interrupts before checking `client->irq`; hardware with no IRQ still has data-ready interrupt bits configured.

## Test/Build Signals

- Build signal: `module_i2c_driver(stk8ba50_driver)` compiles with IIO triggered-buffer support and ACPI matching.
- Probe signal: software reset, interrupt setup, optional IRQ and trigger registration, buffer setup, and IIO registration succeed.
- Runtime signal: raw reads return signed 10-bit values and power back down after direct access.
- Buffer signal: all-axis buffered capture uses a six-byte block read and exposes timestamped IIO samples.
