# Research: sources/linux/drivers/base/regmap/regmap-i2c.c

## Purpose

This file provides multiple regmap-over-I2C and regmap-over-SMBus backends, selecting the best transport for a given adapter and register/value format. It covers raw I2C transfers, SMBus byte and word operations, SMBus block transfers, and several 16-bit register-address EEPROM-style access patterns.

## Important APIs and Data Structures

- Bus implementations:
  - `regmap_i2c`
  - `regmap_smbus_byte`
  - `regmap_smbus_word`
  - `regmap_smbus_word_swapped`
  - `regmap_i2c_smbus_i2c_block`
  - `regmap_i2c_smbus_i2c_block_reg16`
  - `regmap_smbus_byte_word_reg16`
- Core transport callbacks:
  - `regmap_i2c_write()`
  - `regmap_i2c_gather_write()`
  - `regmap_i2c_read()`
  - SMBus-specific read/write helpers for byte, word, swapped word, and block transactions
- Bus selector: `regmap_get_i2c_bus()`
- Public initializers:
  - `__regmap_init_i2c()`
  - `__devm_regmap_init_i2c()`

## Control Flow

Regular raw-I2C access uses `i2c_master_send()` for writes, two-message `i2c_transfer()` for reads, and optional `I2C_M_NOSTART` gather writes when the adapter advertises `I2C_FUNC_NOSTART`. If gather writes are unsupported, the callback returns `-ENOTSUPP` and the regmap core can fall back to linearized writes.

For adapters without plain `I2C_FUNC_I2C`, `regmap_get_i2c_bus()` progressively falls back through SMBus-capable buses based on `config->reg_bits`, `config->val_bits`, and endianness. Notable special cases include:

- 8-bit register, 8-bit value: SMBus byte data.
- 8-bit register, 16-bit value: SMBus word data with either native or swapped endian handling.
- 8-bit register, 8-bit value raw blocks: SMBus I2C block transactions.
- 16-bit register, 8-bit value: either SMBus I2C block plus an address-pointer write, or a byte/word fallback for EEPROM-like devices that auto-increment the current address.

After selecting a bus, the init functions call `__regmap_init()` or `__devm_regmap_init()` with `&i2c->dev` as both the regmap device and context holder.

The selector also inspects `i2c->adapter->quirks`. When the adapter imposes smaller maximum transfer lengths than the static bus definition, it clones the bus structure with `kmemdup()`, reduces `max_raw_read` or `max_raw_write`, and marks `free_on_exit` so the regmap core will release it.

## Dependencies

- Linux I2C and SMBus APIs, including `i2c_transfer()`, `i2c_master_send()`, `i2c_smbus_*()` helpers, and adapter quirks reporting.
- Regmap core for bus abstraction, endian selection, and fallback behavior.

## Integration Points

- Common entry point for I2C client drivers that want a regmap without hand-writing transport logic.
- Cooperates with the regmap core’s gather-write fallback and raw read/write size limiting.
- Uses endian policy from `regmap_get_val_endian()` to decide between normal and swapped word buses.

## Risks

- Bus selection is heavily capability- and format-dependent; a small config mismatch can move a driver onto a less capable backend or fail entirely with `-ENOTSUPP`.
- The 16-bit register SMBus emulation paths assume EEPROM-like address-pointer semantics and sequential current-address reads, which will only be correct for compatible devices.
- Adapter quirk handling subtracts register/pad bytes from `max_write_len`; incorrect config values can reduce usable transfer size more than expected.
- Partial transport success is normalized to `-EIO`, so callers lose detail about short transfers versus other controller behavior.

## Test and Build Signals

- No dedicated tests are embedded in this file.
- The large selector matrix suggests that most confidence comes from adapter capability checks and real-device integration.
- Generic regmap KUnit tests exercise higher-level read/write paths, but transport-specific SMBus fallback branches are not directly unit-tested here.
