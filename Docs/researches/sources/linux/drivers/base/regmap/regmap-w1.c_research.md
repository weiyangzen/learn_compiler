# Research: sources/linux/drivers/base/regmap/regmap-w1.c

## Purpose

This file adapts regmap to 1-Wire slave devices that expose simple register commands. It supports three register/value-width combinations and serializes accesses with the 1-Wire bus mutex.

## Important APIs and Data Structures

- Command constants:
  - `W1_CMD_READ_DATA`
  - `W1_CMD_WRITE_DATA`
- Width-specific accessors:
  - `w1_reg_a8_v8_read()` / `w1_reg_a8_v8_write()`
  - `w1_reg_a8_v16_read()` / `w1_reg_a8_v16_write()`
  - `w1_reg_a16_v16_read()` / `w1_reg_a16_v16_write()`
- Bus selector: `regmap_get_w1_bus()`
- Bus descriptors:
  - `regmap_w1_bus_a8_v8`
  - `regmap_w1_bus_a8_v16`
  - `regmap_w1_bus_a16_v16`
- Public initializers:
  - `__regmap_init_w1()`
  - `__devm_regmap_init_w1()`

## Control Flow

Initialization chooses a bus strictly from `config->reg_bits` and `config->val_bits`, rejecting unsupported combinations with `-ENOTSUPP`.

Each access callback first validates that the requested register fits the configured width. It then locks `sl->master->bus_mutex`, performs `w1_reset_select_slave()` to select the target device, sends either `W1_CMD_READ_DATA` or `W1_CMD_WRITE_DATA`, transmits the register bytes in little-endian order where applicable, and finally reads or writes one or two value bytes.

If slave selection fails, the callbacks return `-ENODEV`. Otherwise they return success without additional transport-level checks.

## Dependencies

- Linux 1-Wire framework (`struct w1_slave`, `w1_reset_select_slave()`, `w1_write_8()`, `w1_read_8()`).
- Regmap core for initialization and high-level behavior.

## Integration Points

- Suitable for simple 1-Wire devices that expose register-like commands rather than arbitrary command sets.
- Uses the device pointer as both regmap owner and bus context, with `container_of()` converting back to `struct w1_slave`.

## Risks

- Only three register/value format combinations are supported.
- The backend assumes the target device implements the specific read and write commands `0x69` and `0x6c`; it is not a generic 1-Wire register protocol.
- Multi-byte values and 16-bit addresses are sent bytewise in a fixed order, so any device with different on-wire ordering would need a separate backend.

## Test and Build Signals

- No file-local tests are present.
- The code is small and largely transport glue, so validation is mostly through integration with compatible 1-Wire devices.
