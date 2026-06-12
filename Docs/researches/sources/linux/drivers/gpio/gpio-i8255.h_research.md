# Research: sources/linux/drivers/gpio/gpio-i8255.h

## Purpose
This header defines the public interface for reusable Intel 8255 GPIO/regmap registration. It lets bus-specific or board-specific drivers configure an 8255-backed gpiochip without duplicating the shared GPIO mapping logic.

## Important APIs/Data Structures
`struct i8255_regmap_config` carries the parent device, regmap, number of PPI devices, optional GPIO names, and optional IRQ domain. `devm_i8255_regmap_register` is the only declared registration API. `i8255_volatile_regmap_range(_base)` provides a helper macro for marking the three data ports volatile.

## Control Flow
The header has no runtime control flow. Its contract is consumed by `gpio-i8255.c`, which validates the config, initializes PPI hardware, and registers the gpio-regmap instance.

## Dependencies
It forward-declares `struct device`, `struct irq_domain`, and `struct regmap` to avoid heavy includes. The macro assumes a caller has access to `regmap_reg_range`.

## Integration Points
Consumers include this header when they can expose 8255 registers through regmap. The optional IRQ domain links interrupt-capable wrappers to gpio-regmap without requiring the shared helper to know bus-specific interrupt details.

## Risks
The documented regmap expectations are part of the ABI: cache must be enabled and control registers must not be volatile. A caller that marks the control register volatile or omits caching may get unreliable direction state. `num_ppi` determines GPIO count, so incorrect values shift all logical offsets.

## Test/Build Signals
Build validation is mainly consumer compilation and namespace use with `devm_i8255_regmap_register`. Static review should ensure each consumer supplies a non-null parent and map, an accurate PPI count, and volatile ranges only for the data registers described by the macro.
