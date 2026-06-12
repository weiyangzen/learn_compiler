# Research: sources/linux/sound/soc/codecs/cirrus_legacy.h

## Purpose

`cirrus_legacy.h` provides a tiny helper for older Cirrus Logic codec drivers that encode a 20-bit device ID across three adjacent registers. It centralizes the regmap bulk read and bit packing.

## Important APIs/data structures

- `cirrus_read_device_id(struct regmap *regmap, unsigned int reg)` reads three bytes starting at `reg`.
- The helper returns a negative regmap error on read failure.
- On success, it builds a 20-bit ID from byte 0 bits 7:0, byte 1 bits 7:0, and byte 2 bits 7:4.

## Control flow

Callers pass a regmap and starting device-ID register. The helper performs `regmap_bulk_read()` into a three-byte stack buffer. If the read fails, the error code is returned. Otherwise, the bytes are shifted and ORed into a single integer device ID.

## Dependencies

The header depends on callers including regmap declarations before use. It uses `ARRAY_SIZE()` and Linux integer types/macros normally available in codec driver translation units.

## Integration points

Legacy Cirrus codec drivers can include this header in their probe or identification paths to compare a packed hardware ID against supported device constants. It avoids repeating the same 3-byte extraction logic in multiple drivers.

## Risks

This header has no include guard in the inspected file, though the single inline helper is unlikely to conflict when included conventionally. It assumes the target regmap reads byte-wide values for the selected registers. Callers must distinguish negative errors from valid positive IDs and ensure the ID register address points at the expected three-byte field.

## Test/build signals

Build signals include successful inclusion in drivers that already include regmap and kernel helper macros. Runtime signals include correct three-byte bus transactions, expected 20-bit IDs for known Cirrus devices, and proper propagation of regmap read errors during probe.
