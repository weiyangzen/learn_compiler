# Research: sources/linux/drivers/base/regmap/regmap-spmi.c

## Purpose

This file implements two regmap transports for SPMI devices: one for base-register commands with 8-bit addresses and one for extended-register commands with 16-bit addresses and chunked transfers.

## Important APIs and Data Structures

- Base transport:
  - `regmap_spmi_base_read()`
  - `regmap_spmi_base_gather_write()`
  - `regmap_spmi_base_write()`
  - `regmap_spmi_base`
  - `__regmap_init_spmi_base()`
  - `__devm_regmap_init_spmi_base()`
- Extended transport:
  - `regmap_spmi_ext_read()`
  - `regmap_spmi_ext_gather_write()`
  - `regmap_spmi_ext_write()`
  - `regmap_spmi_ext`
  - `__regmap_init_spmi_ext()`
  - `__devm_regmap_init_spmi_ext()`

## Control Flow

The base transport assumes a 1-byte register selector. Reads incrementally call `spmi_register_read()` for each requested byte. Writes use a special-case optimization: if the starting address is zero, the first byte is sent with `spmi_register_zero_write()`, then remaining bytes use `spmi_register_write()` one by one.

The extended transport assumes a 2-byte register selector. Both reads and writes split transfers into chunks chosen to match SPMI command efficiencies:

- addresses up to `0xFF` use the short extended commands with up to 16 bytes
- higher addresses use the long extended commands with up to 8 bytes

Each helper advances the address and pointer until the requested byte count is exhausted or an error occurs.

Both transports use `BUG_ON()` to assert the expected register-selector width and rely on regmap core to provide correctly formatted buffers.

## Dependencies

- Linux SPMI APIs for base, extended, and extended-long register access helpers.
- Regmap core for initialization and data formatting.

## Integration Points

- Client drivers choose between base and extended addressing by calling the appropriate exported initializer.
- Endianness defaults are `REGMAP_ENDIAN_NATIVE` for both register and value formatting because the transport operates on already-byte-addressed data streams.

## Risks

- `BUG_ON()` makes malformed regmap formatting a fatal kernel bug rather than a recoverable error.
- The transport is byte-oriented and chunked; callers expecting wider atomic register values must rely on regmap core formatting and device semantics above this layer.
- Client drivers must pick the correct base versus extended initializer themselves.

## Test and Build Signals

- No dedicated tests are included.
- The code is relatively direct, but the chunking behavior for extended accesses is a transport-specific integration point that benefits from real-device validation.
