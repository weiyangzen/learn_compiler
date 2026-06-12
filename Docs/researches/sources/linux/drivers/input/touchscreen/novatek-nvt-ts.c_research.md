# Research: sources/linux/drivers/input/touchscreen/novatek-nvt-ts.c

## Purpose

This file implements an I2C multitouch driver for Novatek NT11205 and NT36672A touchscreen controllers. It reads controller parameters at probe time, validates chip identity, and reports IRQ-driven multitouch slot events.

## Important APIs/Data Structures

- `struct nvt_ts_i2c_chip_data` stores the expected chip ID for a compatible.
- `struct nvt_ts_data` stores the client, input device, reset GPIO, regulators, touchscreen properties, maximum touches, and raw touch buffer.
- `nvt_ts_read_data()` performs a register-addressed I2C read.
- `nvt_ts_irq()` decodes fixed 6-byte touch records with slot and state encoded in byte 0.
- `nvt_ts_start()` and `nvt_ts_stop()` control regulators, reset, and IRQ enable state.

## Control Flow

Probe requires an IRQ, allocates state, gets chip match data, obtains `vcc` and `iovcc` regulators, powers the controller, gets reset GPIO, waits for startup, reads the parameter block, returns the chip to reset and disables regulators, validates width, height, max touches, IRQ type, and chip ID, allocates input, sets axes from the controller parameters, parses touchscreen transforms, initializes MT slots, requests a no-auto-enable threaded IRQ with the controller-provided trigger type, and registers input.

Input open enables regulators, enables IRQ, and releases reset. Input close disables IRQ, asserts reset, and disables regulators. The IRQ handler reads all touch records, skips invalid records, validates one-based slot numbers, maps new/update/release states to active state, decodes 12-bit X/Y, reports positions, syncs the MT frame, and syncs input.

## Dependencies

The driver depends on I2C, regulator bulk APIs, GPIO descriptors, threaded IRQs, input-mt, touchscreen property parsing, unaligned big-endian helpers, and OF/I2C match data.

## Integration Points

OF compatibles `novatek,nt11205-ts` and `novatek,nt36672a-ts` select expected chip IDs. The board must provide IRQ, reset GPIO, and regulators named `vcc` and `iovcc`. The controller parameter block supplies screen size, max touches, and IRQ trigger type.

## Risks

Probe temporarily powers the device to read parameters, then powers it off until input open; regulator/reset sequencing must be correct. Buttons reported by the controller are explicitly unsupported. Bad or unexpected parameter data aborts probe. The IRQ handler reports position even for release records after marking the slot inactive, which should be verified against input core expectations.

## Test/Build Signals

Build requires I2C, regulator, GPIO, OF, and input-mt support. Runtime tests should verify parameter reads, chip ID rejection, IRQ trigger selection, open/close power sequencing, slot number validation, touch new/update/release decoding, and suspend/resume through the input mutex.
