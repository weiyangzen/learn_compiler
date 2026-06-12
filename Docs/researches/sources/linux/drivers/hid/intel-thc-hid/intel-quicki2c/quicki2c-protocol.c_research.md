# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.c

## Purpose
Implements HIDI2C protocol transactions over THC DMA/PIO, including command encoding, descriptor reads, GET/SET/OUTPUT reports, power control, and reset handling.

## Important APIs/data structures
Exports `quicki2c_set_power()`, `quicki2c_get_device_descriptor()`, `quicki2c_get_report_descriptor()`, `quicki2c_get_report()`, `quicki2c_set_report()`, `quicki2c_output_report()`, and `quicki2c_reset()`. Internal helpers build HIDI2C command/write buffers and encode command bitfields. Uses `struct hidi2c_dev_descriptor`, `struct hidi2c_report_packet`, `struct quicki2c_device`, THC DMA/PIO helpers, unaligned accessors, and HIDI2C constants.

## Control flow
Command encoding selects short or optional report-ID format. Write-buffer construction emits command/output/data register sequences plus report length. Descriptor retrieval reads the HID descriptor by PIO and validates BCD version, then reads the report descriptor through software DMA. GET report writes a command and reads a response packet, validating length and report ID before copying to HID buffer. SET/output reports write through TXDMA. Reset sends a reset command, waits for an IRQ-provided zero-length reset acknowledgment, and falls back to a manual PIO read if needed.

## Dependencies
Depends on Linux HID-over-I2C definitions, bitfield helpers, unaligned access, base THC DMA/device APIs, and local QuickI2C device/HID headers.

## Integration points
Called by PCI probe/PM and HID raw_request/output callbacks. Reset acknowledgment is set by the PCI IRQ input-report handler.

## Risks
Report validation requires returned data length to exactly match HID core request length, which may reject devices with variant packet sizing. `quicki2c_set_report()` and output path rely on preallocated `report_buf` being large enough. Reset fallback reads only the length field and treats zero as success.

## Test/build signals
Build validates HIDI2C constants and THC DMA APIs. Runtime signals include successful descriptor reads, reset completion, GET/SET report tests, output report writes, and absence of invalid-packet errors.
