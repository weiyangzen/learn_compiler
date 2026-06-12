# Research: sources/linux/drivers/pinctrl/pinctrl-mcp23s08_i2c.c

## Purpose

This file is the I2C transport front end for MCP23008, MCP23017, and MCP23018 GPIO expanders. It matches I2C/OF devices, creates the correct regmap, fills common MCP23S08 state, and delegates GPIO/pinctrl/IRQ setup to `mcp23s08_probe_one()`.

## Important APIs/Data Structures

- `mcp230xx_probe()` is the I2C probe function.
- `mcp23008_i2c`, `mcp23017_i2c`, and `mcp23018_i2c` are `struct mcp23s08_info` descriptors selecting 8- or 16-bit regmap configs and type IDs.
- `mcp230xx_id` is the I2C device ID table.
- `mcp23s08_i2c_of_match` maps both preferred `microchip,*` compatibles and deprecated `mcp,*` compatibles.
- `mcp230xx_driver` registers the I2C driver.

## Control Flow

At subsystem init time, the file registers the I2C driver. Probe allocates a `struct mcp23s08`, obtains match data, copies register shift, GPIO count, and label, initializes an I2C regmap from the selected common regmap config, copies the client IRQ, sets a generic pinctrl descriptor name, calls `mcp23s08_probe_one()` with the I2C address and type, and stores client data.

## Dependencies

The file depends on the I2C core, regmap I2C support, module infrastructure, and `pinctrl-mcp23s08.h`. All actual GPIO, pinctrl, and interrupt behavior depends on the common implementation in `pinctrl-mcp23s08.c`.

## Integration Points

The driver registers with `subsys_initcall()` so it is available before later subsystem users that may need these GPIOs. It unregisters through `module_exit()`. Firmware integration supports `microchip,mcp23008`, `microchip,mcp23017`, `microchip,mcp23018`, and deprecated `mcp,mcp23008`/`mcp,mcp23017` compatibles.

## Risks

Invalid or missing match data causes probe failure before regmap creation. The descriptor name is shared as `mcp23xxx-pinctrl`, so multiple I2C instances rely on device context rather than a unique descriptor string. Deprecated compatibles remain accepted; removing them would affect old device trees. Probe assumes the common regmap config matches the selected chip's register width and `reg_shift`.

## Test/Build Signals

Build signals include I2C and regmap support plus the common MCP23S08 object. Runtime tests should cover all three I2C variants, I2C ID and OF matching, regmap creation, client IRQ handoff to common code, and early availability from subsystem init ordering.
