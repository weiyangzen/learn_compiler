# Research: sources/linux/drivers/pinctrl/pinctrl-mcp23s08.h

## Purpose

This header defines the shared MCP23S08/MCP230xx data model used by the common driver and its I2C/SPI transport front ends. It declares supported chip type constants, per-type metadata, per-device runtime state, exported regmap configs, and the common probe helper.

## Important APIs/Data Structures

- `MCP_TYPE_S08`, `MCP_TYPE_S17`, `MCP_TYPE_008`, `MCP_TYPE_017`, `MCP_TYPE_S18`, and `MCP_TYPE_018` identify supported SPI and I2C variants.
- `struct mcp23s08_info` carries per-compatible metadata: regmap config, label, type, GPIO count, and register shift flag.
- `struct mcp23s08` stores runtime state including address, IRQ polarity and trigger masks, cached GPIO value, mutex, GPIO chip, regmap, device pointer, pinctrl descriptor/device, and optional reset GPIO.
- `mcp23x08_regmap` and `mcp23x17_regmap` are exported common regmap configurations.
- `mcp23s08_probe_one()` is the shared initialization entry point.

## Control Flow

The header has no executable flow. Transport drivers fill a `struct mcp23s08` from a matched `struct mcp23s08_info`, create an I2C or SPI regmap, then call `mcp23s08_probe_one()` declared here. The common implementation fills the GPIO and pinctrl behavior around that state.

## Dependencies

The header depends on gpiolib, IRQ definitions, mutexes, pinctrl types, and Linux integer types. It forward-declares `struct device` and `struct regmap` so transport code can include it without needing all common implementation details.

## Integration Points

Integration is between `pinctrl-mcp23s08.c`, `pinctrl-mcp23s08_i2c.c`, and `pinctrl-mcp23s08_spi.c`. The header is the only local contract tying transport match tables to the shared GPIO/pinctrl implementation.

## Risks

The `reg_shift` field appears both in `struct mcp23s08_info` and `struct mcp23s08`; transport drivers must copy it correctly or 16-bit register accesses will target the wrong addresses. IRQ rise/fall masks are 16-bit, so extending beyond 16 GPIOs would require structural changes. The `reset_gpio` member is only declared here and obtained in the common probe, so lifetime remains devm-managed by the owning device.

## Test/Build Signals

Build signals include all three MCP23S08-related source files compiling with the same declarations. Static checks should verify every match-table `mcp23s08_info` initializes `regmap`, `type`, `ngpio`, and `reg_shift`, and that no caller passes an uninitialized `struct mcp23s08` into `mcp23s08_probe_one()`.
