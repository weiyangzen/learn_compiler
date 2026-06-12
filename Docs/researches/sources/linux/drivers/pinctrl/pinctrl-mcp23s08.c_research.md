# Research: sources/linux/drivers/pinctrl/pinctrl-mcp23s08.c

## Purpose

This is the common MCP23S08/MCP230xx GPIO expander implementation shared by SPI and I2C transport drivers. It provides regmap configurations, GPIO operations, pull-up pinconf support, optional interrupt-controller behavior, and the exported `mcp23s08_probe_one()` helper used by transport-specific probes.

## Important APIs/Data Structures

- `mcp23x08_regmap` and `mcp23x17_regmap` describe 8-bit and 16-bit register layouts, volatile/precious ranges, cache type, stride, and endian behavior.
- `mcp_read()`, `mcp_write()`, `mcp_update_bits()`, and `mcp_set_bit()` apply `mcp->reg_shift` before regmap access.
- `mcp_pinconf_ops` supports `PIN_CONFIG_BIAS_PULL_UP` through the `MCP_GPPU` register.
- GPIO operations manage `MCP_IODIR`, `MCP_GPIO`, and `MCP_OLAT`.
- `mcp23s08_irq_chip` and `mcp23s08_irq()` implement nested threaded IRQ handling for edge and level modes.
- `mcp23s08_probe_one()` initializes one expander instance and is exported to the I2C and SPI files.

## Control Flow

Transport code allocates and initializes `struct mcp23s08`, creates the regmap, sets label/ngpio/irq/name, and calls `mcp23s08_probe_one()`. The common probe initializes locking and GPIO callbacks, optionally obtains a reset GPIO, verifies and normalizes IOCON bits, configures interrupt polarity/mirror/open-drain settings from firmware properties when the device is an interrupt controller, disables pin interrupts, attaches a GPIO IRQ chip, registers the GPIO chip, registers a pinctrl device with 8- or 16-pin descriptors, and finally requests the threaded parent IRQ if present. The threaded IRQ handler reads interrupt state, masks level interrupts while clearing, samples INTCAP and GPIO, compares against cached GPIO and configured rise/fall/defval state, and dispatches nested child IRQs.

## Dependencies

The file depends on regmap, gpiolib, optional GPIO reset descriptors, IRQ core, pinctrl and generic pinconf, mutex locking, and the shared header `pinctrl-mcp23s08.h`. It is transport-agnostic but requires the caller to provide a working regmap and device-specific metadata.

## Integration Points

The exported regmap configs and `mcp23s08_probe_one()` are consumed by `pinctrl-mcp23s08_i2c.c` and `pinctrl-mcp23s08_spi.c`. Firmware properties include `interrupt-controller`, `microchip,irq-active-high`, `microchip,irq-mirror`, and `drive-open-drain`. GPIO consumers use the registered sleeping GPIO chip, pinctrl consumers use generic pin-level pinconf maps, and IRQ consumers use the nested GPIO IRQ domain.

## Risks

Reading `MCP_GPIO` can clear interrupts, and the code notes this explicitly. IRQ handling is careful but subtle because INTCAP may update per bank and INTF may not show all simultaneous changes. The regmap configs disable internal locking, so all accesses must remain covered by `mcp->lock` where needed. `mcp_pinconf_get()` returns success/failure based on pull-up status but clears `*config` instead of packing the argument, which matches this driver's boolean style but differs from more explicit pinconf getters.

## Test/Build Signals

Build signals include successful compilation of the common file plus at least one I2C or SPI transport user. Runtime tests should cover 8- and 16-bit variants, direction input/output, single and multiple get/set, pull-up pinconf, IOCON normalization, optional reset line behavior, IRQ setup from firmware, and nested IRQ delivery for rising, falling, both-edge, level-high, and level-low trigger types.
