# Research: sources/linux/drivers/base/regmap/regmap-i3c.c

## Purpose

This file binds regmap to I3C devices by translating regmap reads and writes into `i3c_device_do_xfers()` operations in SDR mode.

## Important APIs and Data Structures

- `regmap_i3c_write()`: single outbound transfer for raw writes.
- `regmap_i3c_read()`: two-transfer sequence, first sending register bytes and then receiving value bytes.
- `regmap_i3c`: minimal `struct regmap_bus` containing `.write` and `.read`.
- Public initializers:
  - `__regmap_init_i3c()`
  - `__devm_regmap_init_i3c()`

## Control Flow

Write requests build a one-element `struct i3c_xfer` array with `.rnw = false` and send the caller-provided bytes directly. Read requests build a two-element array: the first element writes the register selector bytes and the second reads the requested payload. Both paths call `i3c_device_do_xfers()` with `I3C_SDR`.

Initialization is simple: the exported init helpers pass `&i3c->dev` as both the owning device and the bus context to regmap core, with no additional capability checks or transport-specific config validation.

## Dependencies

- `linux/i3c/device.h` and `linux/i3c/master.h` for `struct i3c_device`, `struct i3c_xfer`, and `i3c_device_do_xfers()`.
- Regmap core for all formatting, caching, and locking behavior.

## Integration Points

- Serves I3C client drivers that already know their register and value widths via `struct regmap_config`.
- Leaves endianness and framing entirely to generic regmap formatting; the backend only ships the prepared byte sequences.

## Risks

- There is no local validation of register width, value width, or transfer size; misconfigured regmap formatting will produce syntactically valid I3C transactions with semantically wrong payloads.
- Only SDR transfers are used, so the backend does not exploit optional HDR modes or other I3C-specific optimizations.
- No gather-write or async support is provided.

## Test and Build Signals

- No file-local tests exist.
- Build coverage is straightforward because the backend is small.
- Practical validation likely depends on transport integration with actual I3C hardware and on generic regmap tests for core semantics.
