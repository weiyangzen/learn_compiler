# Research: sources/linux/drivers/tty/serial/sc16is7xx.h

## Purpose
`sc16is7xx.h` is the shared interface between the SC16IS7xx common UART core and its SPI/I2C transport drivers. It exposes chip type metadata, common regmap configuration, firmware match table, and probe/remove helper APIs.

## Important APIs/Data Structures
- `SC16IS7XX_MAX_PORTS` defines the maximum UART channels per chip as two.
- `struct sc16is7xx_devtype` carries a fixed-size name plus `nr_gpio` and `nr_uart`.
- Extern devtype declarations cover `sc16is74x`, `sc16is750`, `sc16is752`, `sc16is760`, and `sc16is762`.
- `sc16is7xx_regcfg` is the base regmap configuration copied by bus drivers.
- `sc16is7xx_dt_ids` is the shared OF match table.
- `sc16is7xx_probe()` and `sc16is7xx_remove()` are the transport-independent lifecycle entry points.

## Control Flow
- Transport probes include this header, match a `sc16is7xx_devtype`, copy `sc16is7xx_regcfg`, create one regmap per UART channel, and call `sc16is7xx_probe()`.
- Transport removes call `sc16is7xx_remove()` on the parent bus device.
- `sc16is7xx_regmap_name()` and `sc16is7xx_regmap_port_mask()` let transports build per-port regmap names and address flag masks while keeping the common channel encoding in one place.

## Dependencies
- Includes `mod_devicetable.h`, `regmap.h`, and basic Linux types.
- Forward-declares `struct device`, relying on implementers to include the bus-specific device headers.

## Integration Points
- The header is used by `sc16is7xx.c`, `sc16is7xx_i2c.c`, and `sc16is7xx_spi.c`.
- It forms the module namespace boundary: common code exports symbols, bus modules import the common namespace.

## Risks
- `SC16IS7XX_MAX_PORTS` and each devtype's `nr_uart` must stay aligned with hardware variants and bus wrapper array sizing.
- Any change to regmap mask semantics must be coordinated with both SPI and I2C transports because the helper is shared.
- The fixed `name[10]` field is enough for current names but is a latent constraint for future variant strings.

## Test/Build Signals
- Header correctness is validated indirectly by building the common core plus both transport modules.
- Successful transport probing confirms the devtype, regmap config, and probe signature remain compatible.
