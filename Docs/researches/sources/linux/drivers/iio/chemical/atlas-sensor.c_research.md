# Research: sources/linux/drivers/iio/chemical/atlas-sensor.c

## Purpose
This I2C IIO driver supports Atlas Scientific OEM SM sensors for pH, electrical conductivity, ORP, dissolved oxygen, and RTD temperature. It provides direct reads, temperature compensation writes where applicable, calibration status checks, runtime PM, and triggered buffer support.

## Important APIs/data structures
`struct atlas_data` stores the I2C client, trigger, chip descriptor, regmap, IRQ work, interrupt enable flag, and scan buffer. `struct atlas_device` contains channel table, channel count, primary data register, calibration callback, and wake delay. Per-device channel arrays define raw/scale channels and timestamps. Calibration helpers inspect device-specific status registers.

## Control flow
Probe allocates an IIO device and trigger, initializes an 8-bit regmap, checks calibration, registers the trigger, sets up a triggered buffer, optionally requests an IRQ, powers the device, enables runtime PM, and registers IIO. Direct reads resume the device, wait after resume if needed, bulk-read a 32-bit register, and autosuspend. IRQs queue `irq_work`, which polls the IIO trigger; the trigger handler bulk-reads enabled scan channels and pushes a timestamped buffer sample. Buffer enable/disable toggles device interrupts and runtime PM references.

## Dependencies
The file depends on I2C, regmap I2C, IIO triggers and triggered buffers, IRQ and IRQ work, runtime PM, endian helpers, and direct-mode claiming.

## Integration points
It binds to `atlas,*-sm` I2C IDs and OF compatibles. It integrates with IIO direct attributes, software buffer mode, own-device triggers, runtime autosuspend, and optional data-ready IRQs.

## Risks
Calibration callback is mandatory for most entries; RTD has no callback, so probe must only call through valid descriptors in practice. Direct reads claim direct mode to avoid racing buffers. Temperature write accepts only 0 to 20000 and scales by `/10`, so unit expectations must match userspace ABI.

## Test/build signals
Build requires I2C, REGMAP_I2C, IIO buffers/triggers, and IRQ_WORK. Runtime checks include compatible-specific channel sets, calibration warnings, direct raw/scale reads, temperature-compensation writes, trigger registration, IRQ-driven buffer pushes, runtime suspend/resume power writes, and cleanup on probe/remove failures.
