# Research: sources/linux/sound/soc/codecs/src4xxx.h

## Purpose
This header defines SRC4XXX/SRC4392 register addresses, bit masks, helper macros, and exported core entry points for the SRC4XXX codec driver.

## Important APIs/data structures
Important exports are `src4xxx_probe(struct device *, struct regmap *, void (*switch_mode)(struct device *))` and `src4xxx_regmap_config`. Register definitions cover reset/power, Port A/B bus format and clock registers, transmitter control, receiver control/PLL/status, GPIO, SRC control, read-only receiver/status/subcode fields, and I/O ratio registers. `SRC4XXX_BUS_FMT(id)` and `SRC4XXX_BUS_CLK(id)` map DAI IDs to per-port registers.

## Control flow
The header has no executable logic. The C core uses these constants during reset, DAPM control definitions, DAI format selection, MCLK divider programming, PLL setup, volatile-register filtering, and regmap defaults.

## Dependencies
It assumes kernel `struct device` and `struct regmap` declarations are visible from including files. The bus glue and core include it directly.

## Integration points
The header is the contract between `src4xxx-i2c.c` and `src4xxx.c`: bus drivers supply a regmap configured by `src4xxx_regmap_config`, and the core registers ASoC DAIs via `src4xxx_probe()`.

## Risks
Only a subset of the chip register space is named and used. The optional `switch_mode` probe argument is declared but currently not consumed by the core implementation, which may surprise future bus variants.

## Test/build signals
Build coverage should ensure both core and I2C glue include this header without missing prototypes. Runtime signal is correct register programming through the macros for Port A ID 0 and Port B ID 1.
