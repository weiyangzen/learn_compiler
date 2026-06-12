# Research: sources/linux/drivers/iio/imu/adis_trigger.c

## Purpose

This file provides common IIO trigger setup for ADIS IMU drivers. It allocates a data-ready trigger, validates IRQ trigger flags against device capabilities, wires trigger enable/disable to ADIS IRQ control, requests the hardware IRQ, and registers the managed IIO trigger.

## Important APIs/Data Structures

- `devm_adis_probe_trigger()` is the exported setup function in namespace `IIO_ADISLIB`.
- `adis_data_rdy_trigger_set_state()` calls `adis_enable_irq(adis, state)` when the IIO trigger is enabled or disabled.
- `adis_trigger_ops` provides the IIO trigger `.set_trigger_state` callback.
- `adis_validate_irq_flag()` normalizes or rejects `adis->irq_flag` depending on whether the device has FIFO support and whether it uses unmasked data-ready behavior.

## Control Flow

- Trigger setup allocates a trigger named from the IIO device name and ID, attaches `struct adis` as trigger private data, validates IRQ flags, requests the IRQ, and registers the trigger.
- If no explicit IRQ edge/level flag is set, validation defaults to `IRQF_TRIGGER_RISING` for compatibility.
- Non-FIFO devices accept rising or falling edge data-ready interrupts and request a normal IRQ handler.
- FIFO devices accept high or low level watermark interrupts and request a threaded IRQ with `IRQF_ONESHOT`.
- Devices marked `unmasked_drdy` get `IRQF_NO_AUTOEN` because the interrupt cannot be masked at request time.

## Dependencies

- Depends on Linux IRQ APIs, SPI device IRQ metadata, IIO trigger core, and ADIS common APIs from `<linux/iio/imu/adis.h>`.
- Uses `iio_trigger_generic_data_rdy_poll` as the common IRQ callback that polls the IIO trigger.

## Integration Points

- Called by `devm_adis_setup_buffer_and_trigger_with_attrs()` when an ADIS SPI device has an IRQ.
- Device drivers are responsible for setting `adis->irq_flag` and `adis->data` capability bits before calling into this helper.
- Trigger state changes flow back into each driver through `adis_enable_irq()`, allowing device-specific interrupt enable registers to be controlled by the generic trigger.

## Risks

- FIFO and non-FIFO devices require different IRQ types. Passing an edge trigger for FIFO or a level trigger for non-FIFO returns `-EINVAL`.
- Defaulting to rising edge preserves legacy behavior but may be wrong for hardware wired active-low unless the firmware/driver sets the flag.
- `unmasked_drdy` devices depend on `IRQF_NO_AUTOEN`; requesting them enabled could cause interrupts before the IIO trigger is fully registered.

## Test/Build Signals

- Build signal: exports `devm_adis_probe_trigger` in `IIO_ADISLIB` and requires IIO trigger support.
- Probe signal: valid IRQ flags lead to a registered trigger visible through IIO trigger infrastructure.
- Runtime signal: enabling/disabling the trigger should call into `adis_enable_irq()` and data-ready/watermark interrupts should drive IIO poll functions.
