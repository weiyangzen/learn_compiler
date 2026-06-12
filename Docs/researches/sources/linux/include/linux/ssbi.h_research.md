# Research: sources/linux/include/linux/ssbi.h

## Purpose
This header declares Qualcomm SSBI bus read/write helpers and small regmap-compatible single-byte adapters.

## Important APIs/Data Structures
The key APIs are `ssbi_write()`, `ssbi_read()`, `ssbi_reg_read()`, and `ssbi_reg_write()`. The inline reg helpers use a `struct device`-style context pointer and 8-bit register values.

## Control Flow
Bulk operations are implemented outside the header. The inline read helper calls `ssbi_read()` for one byte and copies it into an `unsigned int` on success. The inline write helper narrows the value to `u8` and calls `ssbi_write()` for one byte.

## Dependencies
It depends on Linux integer types and an externally defined `struct device` context used by the implementation.

## Integration Points
SSBI device drivers and regmap glue can use these helpers to access single-byte registers over an SSBI bus.

## Risks
Risks include truncating writes larger than 8 bits, passing an invalid context pointer, using register addresses beyond the implementation's supported range, and ignoring negative return codes.

## Test/Build Signals
Signals include SSBI driver builds, regmap read/write smoke tests, error propagation from `ssbi_read()`/`ssbi_write()`, and devices with known one-byte register behavior.
