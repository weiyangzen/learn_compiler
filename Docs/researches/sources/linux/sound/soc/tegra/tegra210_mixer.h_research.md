# Research: sources/linux/sound/soc/tegra/tegra210_mixer.h

## Purpose
This header defines the Tegra210 mixer register offsets, stride math, RAM control fields, limits, and private state used by `tegra210_mixer.c`.

## Important APIs/Data Structures
The header defines RX, TX, and global mixer register offsets, including RX CIF/control/peak registers, TX enable/CIF/adder registers, and gain/peak RAM access registers. `TEGRA210_MIXER_REG_STRIDE` is the key layout constant for repeated RX/TX instances.

`TEGRA210_MIXER_RX_MAX` is 10 and `TEGRA210_MIXER_TX_MAX` is 5. `struct tegra210_mixer_gain_params` stores nine polynomial coefficients, one gain value, and four duration parameters. `struct tegra210_mixer` stores cached gain values for every RX input plus the component regmap.

## Control Flow
The header has no executable flow, but its constants drive the loops and macros in `tegra210_mixer.c`: DAI generation, route generation, per-input gain RAM address selection, and register readable/writeable normalization.

## Dependencies
The header relies on `struct regmap` being visible from included kernel headers in the C file. It is directly included by the mixer implementation and indirectly constrains ALSA controls generated there.

## Integration Points
The register definitions represent the hardware interface used by the mixer platform driver. The RX/TX limits and strides are also part of the integration contract with DAPM routes and DAI IDs: RX DAI IDs map directly to input indices, and TX IDs are offset by `TEGRA210_MIXER_RX_MAX`.

## Risks
Any change to `TEGRA210_MIXER_REG_STRIDE`, RX/TX counts, or gain RAM address stride affects DAI IDs, register access callbacks, and control-private register values together. The header exposes no function prototypes, so all integration is through the platform driver in the C file.

## Test/Build Signals
Build checks should compile `tegra210_mixer.c` with this header and verify all macro-generated register addresses remain within `TEGRA210_MIXER_CTRL`. Runtime validation should confirm that all ten `gain_value[]` entries map to distinct RAM address windows.
