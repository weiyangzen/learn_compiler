# Research: sources/linux/drivers/base/regmap/regmap-sdw-mbq.c

## Purpose

This file implements a regmap backend for SoundWire SDCA MBQ controls, where a logical register value may span multiple byte-queue registers and transactions may need to defer and retry while a function reports busy.

## Important APIs and Data Structures

- `struct regmap_mbq_context`: runtime context holding the device, `sdw_slave`, caller-supplied MBQ policy, readable-register callback, and computed value size.
- Helpers:
  - `regmap_sdw_mbq_size()`
  - `regmap_sdw_mbq_deferrable()`
  - `regmap_sdw_mbq_poll_busy()`
  - `regmap_sdw_mbq_write_impl()`
  - `regmap_sdw_mbq_read_impl()`
  - `regmap_sdw_mbq_gen_context()`
- Main callbacks:
  - `regmap_sdw_mbq_write()`
  - `regmap_sdw_mbq_read()`
- Public initializers:
  - `__regmap_init_sdw_mbq()`
  - `__devm_regmap_init_sdw_mbq()`

## Control Flow

Initialization validates that register addresses are 32 bits wide, `pad_bits` is zero, and `val_bits` fits in an `unsigned int`. It then allocates a managed context, copies the optional `struct regmap_sdw_mbq_cfg`, derives the value size in bytes, and stores the regmap readable-register callback for later busy polling decisions.

For each access, the backend first determines the effective MBQ width with `regmap_sdw_mbq_size()`. This may come from the fixed regmap value width or from a per-register callback supplied in `mbq_config`.

Writes use `regmap_sdw_mbq_write_impl()`, which programs all but the final byte through `SDW_SDCA_MBQ_CTL(reg)` and commits the least-significant byte to the target register itself. Reads do the inverse: read the main register first, then fetch remaining bytes from the MBQ control register and assemble the result by shifting successive bytes upward.

If either low-level access returns `-ENODATA`, the public read/write wrappers treat that as a deferrable/busy indication. They optionally warn if the register was not declared deferrable, poll the SDCA function-status busy bit via `regmap_sdw_mbq_poll_busy()`, and retry the transaction once.

## Dependencies

- SoundWire core and SDCA register macros.
- `read_poll_timeout()` and sleep helpers for busy polling.
- Regmap core for initialization and for the readable-register policy callback.

## Integration Points

- Designed for SDCA function-control spaces where logical controls exceed one byte.
- Accepts caller policy through `struct regmap_sdw_mbq_cfg` for:
  - per-register MBQ size
  - deferrable-control classification
  - retry and timeout timing
- Uses the device’s `readable_reg` predicate to decide whether the function-status register can be polled or whether it must fall back to a fixed sleep.

## Risks

- Busy/deferred handling intentionally retries only once; devices needing repeated retries or richer timeout policy would require backend changes.
- Correctness depends on the caller supplying coherent MBQ-size and deferrable callbacks for the addressed controls.
- The code assumes little-endian register/value formatting at the regmap layer and assembles values bytewise; a misconfigured `val_bits` policy would distort multi-byte controls.

## Test and Build Signals

- No dedicated tests are included here.
- Validation primarily relies on SoundWire/SDCA integration behavior and on build-time API compatibility.
- The file contains explicit logging for timeout and unexpected-deferral cases, which are important runtime diagnostics.
