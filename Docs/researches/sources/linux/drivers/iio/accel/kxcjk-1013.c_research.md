# Research: sources/linux/drivers/iio/accel/kxcjk-1013.c

## Purpose

This I2C IIO driver supports Kionix KXCJK-1013-family accelerometers, including KXCJ91008, KXTJ2-1009, KXTF9, and KX023-1025 variants. It implements direct reads, scale/ODR control, threshold motion events, data-ready and motion triggers, triggered buffering, ACPI quirks, regulators, and runtime/system PM.

## Important APIs/Data Structures

`struct kxcjk1013_data` stores the I2C client, data-ready and motion triggers, mount matrix, mutex, scan buffer, ODR/range/wake settings, interrupt polarity, trigger/event state, timestamp, and selected chipset info. `struct kx_chipset_info` points at variant-specific register maps and startup-time tables. Static ODR maps, scale table, event spec, channel specs, and trigger ops define the IIO ABI.

## Control Flow

Probe allocates an IIO device, reads platform or firmware orientation, enables `vdd`/`vddio`, delays for power-up, selects variant info from I2C or ACPI data, initializes the chip in standby, sets 12-bit mode, range, ODR, interrupt polarity, and operation mode. If IRQ is available and not blocked by the SMO8500 ACPI type, it requests a threaded IRQ and registers data-ready and motion triggers. It then sets up a triggered buffer, enables runtime PM, and registers the IIO device. IRQ top half timestamps and polls the active trigger; the thread reports motion events when enabled.

## Dependencies

The driver depends on I2C/SMBus, ACPI helpers and DSM for some 2-in-1s, regulators, PM runtime, IIO events/triggers/buffers, and Kionix platform data for interrupt polarity/orientation.

## Integration Points

It binds I2C, OF, and ACPI IDs. Userspace sees accel channels with mount matrix, scale/sample-frequency attributes, threshold event controls, and IIO triggers. Runtime PM coordinates direct reads, event enablement, and buffer operation with sensor standby/operation modes.

## Risks

Variant register maps differ substantially, so `kx_chipset_regs` correctness is critical. Motion events and motion triggers share interrupt state; disable paths deliberately preserve event state when needed. ACPI-specific KIOX010A/020A labels and DSM calls affect convertible keyboard/touchpad behavior. Startup delay tables are variant-specific and affect runtime resume correctness.

## Test/Build Signals

Build with I2C, ACPI optional, regulators, and IIO trigger/event support. Runtime checks include probe for all match tables, mount matrix reading, raw reads, ODR/scale writes, data-ready trigger capture, motion threshold event generation, ACPI KIOX/SMO8500 behavior, runtime autosuspend/resume delay, and remove cleanup of triggers/buffer.
