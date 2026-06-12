# Research: sources/linux/include/linux/hid-over-i2c.h

## Purpose
This header defines the HID-over-I2C protocol wire structures, command fields, report packet sizing helpers, and device descriptor layout.

## Important APIs/Data Structures
It declares `enum hidi2c_report_type`, `enum hidi2c_power_state`, `enum hidi2c_opcode`, `struct hidi2c_report_packet`, and packed `struct hidi2c_dev_descriptor`. Macros define register/length sizes, packet length conversions, command bit masks, optional report ID handling, and descriptor BCD version.

## Control Flow
Drivers use descriptor register fields to discover report, input, output, command, and data registers. Command construction packs report ID, report type, opcode, and optional third-byte report ID into little-endian command data.

## Dependencies
It depends on `linux/bits.h` for `GENMASK` and Linux fixed-width/endian types such as `__le16` and `u8`.

## Integration Points
HID-over-I2C transport drivers include this file when parsing ACPI/firmware-discovered devices and when issuing HID class operations over I2C registers.

## Risks
The command opcode macro is duplicated in the source, which is harmless but easy to miss during maintenance. Incorrect little-endian conversion, report length subtraction, or optional report-ID handling can desynchronize I2C transactions.

## Test/Build Signals
Build should cover HID I2C transport code. Runtime tests should read descriptors, reset devices, fetch report descriptors, transfer input/output/feature reports, and validate report IDs below and above `HIDI2C_CMD_MAX_RI`.
