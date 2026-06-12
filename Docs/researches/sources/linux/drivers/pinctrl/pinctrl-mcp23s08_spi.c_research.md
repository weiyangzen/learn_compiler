# Research: sources/linux/drivers/pinctrl/pinctrl-mcp23s08_spi.c

## Purpose

This file is the SPI transport front end for MCP23S08, MCP23S17, and MCP23S18 GPIO expanders. It supports up to eight chips behind one chip select using hardware addresses selected by `microchip,spi-present-mask`, creates per-chip regmaps, and delegates common GPIO/pinctrl/IRQ setup to `mcp23s08_probe_one()`.

## Important APIs/Data Structures

- `struct mcp23s08_driver_data` stores aggregate GPIO count, address-indexed chip pointers, and flexible-array chip storage.
- `mcp23sxx_spi_regmap` defines custom regmap bus callbacks for SPI write, gather-write, and read framing.
- `mcp23s08_spi_regmap_init()` labels each chip, copies the selected regmap config, assigns a per-address regmap name, and initializes regmap over the custom SPI bus.
- `mcp23s08_probe()` parses present-mask, allocates chip storage, initializes each populated address, and calls `mcp23s08_probe_one()`.
- Match data descriptors define S08, S17, and S18 variants.

## Control Flow

At subsystem init time, the SPI driver is registered. Probe obtains match data, reads `microchip,spi-present-mask` or deprecated `mcp,spi-present-mask`, validates that at least one and fewer than eight address bits are set, allocates one common-state object per present chip, and iterates each set address. For each chip, it sets the parent IRQ, initializes a regmap and labels, creates a unique pinctrl descriptor name, calls the common probe with SPI opcode address `0x40 | (addr << 1)`, and accumulates GPIO count. The regmap bus prepends the opcode/address byte and sets the read bit for reads.

## Dependencies

The file depends on SPI core APIs, firmware property APIs, regmap, module infrastructure, and the common MCP23S08 header/implementation. Common GPIO, pinctrl, and IRQ behavior is not implemented here.

## Integration Points

The driver supports SPI IDs and OF compatibles for `microchip,mcp23s08`, `microchip,mcp23s17`, `microchip,mcp23s18`, plus deprecated `mcp,mcp23s08` and `mcp,mcp23s17`. It registers with `subsys_initcall()` to make GPIO expanders available early. Multiple chips on one chip select are represented as independent GPIO/pinctrl registrations sharing the same SPI device and IRQ.

## Risks

The present-mask validation rejects `>= BIT(8)`, so bit 7 is allowed but bit 8 and above are invalid. The loop assigns `data->mcp[addr] = &data->chip[--chips]`, filling the flexible array backward; this works with the counted allocation but is non-obvious. Multiple addressed chips share `spi->irq`, so common IRQ behavior must tolerate shared parent IRQs. Each regmap config is copied to override `name`; forgetting this would cause cache/name collisions.

## Test/Build Signals

Build signals include SPI, regmap, firmware property, and common MCP23S08 support. Runtime tests should verify present-mask parsing, all three SPI variants, multiple chips behind one chip select, correct SPI read/write framing, unique pinctrl names per address, shared IRQ behavior, and early subsystem init registration.
