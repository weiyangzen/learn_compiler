# Research: sources/linux/drivers/soc/cirrus/soc-ep93xx.c

## Purpose
Registers Cirrus EP93xx SoC identity and creates auxiliary devices for pinctrl, clock, and reset controllers that need coordinated access to software-locked syscon registers.

## Important APIs/Data Structures
`struct ep93xx_map_info` holds the syscon regmap, MMIO base, and spinlock. `struct ep93xx_regmap_adev` is allocated for each auxiliary device and receives function pointers `ep93xx_regmap_write()` and `ep93xx_regmap_update_bits()`. Revision helpers decode `EP93XX_SYSCON_SYSCFG`.

## Control Flow
`ep93xx_syscon_probe()` gets the model from OF match data, obtains the syscon regmap and MMIO resource, registers SoC bus attributes, creates shared map info, then registers model-specific pinctrl, revision-specific clock, and reset auxiliary devices.

## Dependencies
Depends on OF/syscon/regmap, auxiliary bus, SOC_BUS, and Cirrus EP93xx public definitions.

## Integration Points
Auxiliary devices consume the shared regmap/base/lock and write/update callbacks. SoC identity appears on the SoC bus. The driver binds to `cirrus,ep93*-syscon` compatibles.

## Risks
Software-lock writes must be serialized; the spinlock guards the magic unlock plus target write. Controller registration failures are logged but do not fail probe after SoC registration, so partial child availability is possible.

## Test/Build Signals
Boot on EP93xx should register SoC attributes and auxiliary devices named `pinctrl-ep9301/9307/9312`, `clk-ep93xx` or `clk-ep93xx.e2`, and `reset-ep93xx`.
