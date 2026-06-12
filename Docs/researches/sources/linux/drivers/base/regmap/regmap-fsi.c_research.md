# Research: sources/linux/drivers/base/regmap/regmap-fsi.c

## Purpose

This file adapts the regmap core to IBM FSI-attached devices by selecting a `regmap_bus` implementation that matches register width, value width, and value endianness, then forwarding single-register accesses through `fsi_slave_read()` and `fsi_slave_write()`.

## Important APIs and Data Structures

- Five transport variants:
  - `regmap_fsi8`
  - `regmap_fsi16`
  - `regmap_fsi16le`
  - `regmap_fsi32`
  - `regmap_fsi32le`
- Selection helper: `regmap_get_fsi_bus()`
- Public initializers:
  - `__regmap_init_fsi()`
  - `__devm_regmap_init_fsi()`

Each bus variant only implements `reg_write` and `reg_read`, so this backend is strictly single-register oriented.

## Control Flow

Initialization begins in `__regmap_init_fsi()` or the devm variant. Both call `regmap_get_fsi_bus()`, which accepts `reg_bits` of 8, 16, or 32 and then chooses a bus based on `val_bits` and `regmap_get_val_endian()`. Unsupported combinations return `-EOPNOTSUPP`.

The selected read and write callbacks call into the FSI slave abstraction with a native-width temporary variable. The `le` variants intentionally use `__be16` or `__be32` buffers plus endian conversion helpers so that a little-endian register view can be represented over the wire when the platform uses big-endian transfer order.

Value-size callbacks reject writes that would overflow the configured width, for example values above `0xff` on the 8-bit bus and above `0xffff` on the 16-bit buses.

## Dependencies

- `linux/fsi.h` for `struct fsi_device`, `fsi_slave_read()`, and `fsi_slave_write()`.
- Regmap core for initializer plumbing and endian policy (`regmap_get_val_endian()`).
- Standard module export infrastructure.

## Integration Points

- Exposes regmap initialization helpers for FSI client drivers.
- Passes `fsi_dev->slave` as the bus context while using `fsi_dev->dev` as the regmap device.
- Defers locking, caching, and range semantics to generic regmap code.

## Risks

- Only a narrow matrix of `reg_bits`/`val_bits` combinations is supported; callers must match the transport exactly.
- This backend does not offer bulk or gathered transfers, so performance depends on regmap core fallbacks and the FSI transport cost.
- Endianness selection is subtle because the implementation uses big-endian temporary types for the `le` buses; a driver relying on the wrong `val_format_endian` would silently access incorrect values.

## Test and Build Signals

- No file-local tests are present.
- Build coverage depends on FSI and regmap configuration.
- Behavior is indirectly covered by generic regmap testing patterns, but this backend’s transport-specific selection matrix appears to rely on integration testing with real FSI devices.
