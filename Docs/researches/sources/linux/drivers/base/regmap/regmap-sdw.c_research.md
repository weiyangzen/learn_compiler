# Research: sources/linux/drivers/base/regmap/regmap-sdw.c

## Purpose

This file implements the standard SoundWire regmap transport for direct byte-stream register access using no-PM SoundWire read and write helpers.

## Important APIs and Data Structures

- Access callbacks:
  - `regmap_sdw_write()`
  - `regmap_sdw_gather_write()`
  - `regmap_sdw_read()`
- Config validator: `regmap_sdw_config_check()`
- Bus descriptor: `regmap_sdw`
- Public initializers:
  - `__regmap_init_sdw()`
  - `__devm_regmap_init_sdw()`

## Control Flow

The backend expects regmap to format registers as 32-bit little-endian addresses. `regmap_sdw_write()` treats the first 4 bytes of the payload as the destination address, then writes the remaining bytes to that address with `sdw_nwrite_no_pm()`. `regmap_sdw_gather_write()` receives register and value buffers separately and performs the same operation without needing a linearized buffer. Reads decode the 32-bit little-endian register buffer and pass it to `sdw_nread_no_pm()`.

Before regmap creation, `regmap_sdw_config_check()` rejects unsupported configurations:

- `reg_bits` must be 32.
- `pad_bits` must be 0.
- `can_multi_write` must be false because the backend only supports bulk byte writes, not multi-register write sequences.

## Dependencies

- SoundWire core and no-PM access helpers.
- Regmap core for formatting, locking, caching, and initialization.

## Integration Points

- Intended for SoundWire slave drivers that want standard regmap behavior over native SoundWire register access.
- Uses little-endian defaults for both register and value formatting so generic regmap byte packing matches the SoundWire register address convention.

## Risks

- The backend assumes 32-bit register addresses encoded in little-endian order; mismatched caller configuration will break accesses.
- Multi-register write sequences are explicitly unsupported even if a driver conceptually has them.
- No runtime PM integration exists here because all accesses use `_no_pm` helpers.

## Test and Build Signals

- No local tests are present.
- The configuration guard provides useful early build/runtime failure for unsupported regmap setups.
- Runtime validation depends on SoundWire slave integration.
