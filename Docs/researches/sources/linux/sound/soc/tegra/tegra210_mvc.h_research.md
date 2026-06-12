# Research: sources/linux/sound/soc/tegra/tegra210_mvc.h

## Purpose
This header defines the Tegra210 MVC hardware register map, field masks, curve constants, gain parameter layout, and driver-private state for `tegra210_mvc.c`.

## Important APIs/Data Structures
The register definitions cover RX and TX XBAR-facing status/interrupt/CIF registers, global MVC enable/reset/status/control registers, per-channel init/target volume windows, duration/polynomial registers, config RAM, peak value, and config error type.

The key field macros are `TEGRA210_MVC_EN`, mute mask/shift helpers, per-channel control enable, curve type, volume switch trigger, RAM control bits, and channel register offset macros. `enum { CURVE_POLY, CURVE_LINEAR }` defines the two volume curves.

`struct tegra210_mvc_gain_params` stores gain polynomial and transition timing constants. `struct tegra210_mvc` stores converted volume for up to eight channels, current curve type, saved control register value, and the regmap pointer.

## Control Flow
The header contributes no executable logic. It defines the address arithmetic used by the C file to iterate channel registers and derive channel indices from ALSA control-private register addresses.

## Dependencies
The header assumes kernel integer types and `struct regmap` are available from the including C file's headers. It is only coupled to the MVC implementation in this file set.

## Integration Points
The macros define how ALSA controls map to per-channel target volume registers and how the runtime PM resume path restores control state. CIF and DAPM integration occurs in the C file but is grounded in these register constants.

## Risks
`REG_SIZE` and `TEGRA210_MVC_REG_OFFSET()` are generic names in a driver header and could collide if included more broadly. Volume conversion depends on the curve constants staying ordered as expected by the control enum and register field.

## Test/Build Signals
Build coverage should compile the MVC C file with this header and catch macro or type visibility issues. Behavioral checks should validate that channels 1-8 resolve to the expected init/target register offsets and that mute masks are shifted consistently by `TEGRA210_GET_MUTE_VAL()`.
