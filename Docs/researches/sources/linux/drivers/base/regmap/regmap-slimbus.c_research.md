# Research: sources/linux/drivers/base/regmap/regmap-slimbus.c

## Purpose

This file maps regmap operations onto SLIMbus byte transactions, supporting 16-bit register addresses and 8-bit values.

## Important APIs and Data Structures

- Transport callbacks:
  - `regmap_slimbus_write()`
  - `regmap_slimbus_read()`
- Bus selector: `regmap_get_slimbus()`
- Bus descriptor: `regmap_slimbus_bus`
- Public initializers:
  - `__regmap_init_slimbus()`
  - `__devm_regmap_init_slimbus()`

## Control Flow

The selector accepts only `config->reg_bits == 16` and `config->val_bits == 8`; anything else returns `-ENOTSUPP`.

Writes expect regmap to supply a buffer whose first two bytes encode the target register in little-endian order. The backend passes that address and the remaining payload bytes to `slim_write()`. Reads pass the 16-bit register selector and requested length to `slim_read()`.

Initialization then wraps the chosen bus and `struct slim_device` context in generic regmap creation.

## Dependencies

- Linux SLIMbus API (`slim_read()`, `slim_write()`, `struct slim_device`).
- Regmap core for byte formatting and lifecycle management.

## Integration Points

- Useful for SLIMbus client devices with simple byte-valued register maps.
- Uses little-endian default formatting for both register and value bytes.

## Risks

- The backend supports only one narrow register/value format combination.
- It assumes the host CPU can safely dereference the 16-bit register selector from the provided buffer, so correctness depends on regmap formatting matching the declared endianness.
- No gather-write, async, or capability probing is provided.

## Test and Build Signals

- No dedicated tests are present.
- The code is small, so most confidence comes from simple format gating and runtime integration with SLIMbus devices.
