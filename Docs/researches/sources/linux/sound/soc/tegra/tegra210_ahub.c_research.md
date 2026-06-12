# Research: sources/linux/sound/soc/tegra/tegra210_ahub.c

## Purpose
This file implements the Tegra AHUB audio crossbar ASoC component. It exposes XBAR DAIs and DAPM mux controls that route audio between ADMAIF, I2S, DMIC, SFC, MVC, AMX, ADX, MIXER, ASRC, OPE, DSPK, and related AHUB endpoints across Tegra210, Tegra186/Tegra234, and Tegra264 layouts.

## Important APIs/Data Structures
- `tegra_ahub_get_value_enum` and `tegra_ahub_put_value_enum`: custom wide mux control callbacks for routes whose selector spans multiple 32-bit register partitions.
- SoC-specific DAI arrays: `tegra210_ahub_dais`, `tegra186_ahub_dais`, and `tegra264_ahub_dais`.
- SoC-specific mux text/value arrays: map user-visible route names to `MUX_VALUE(part, bit)` hardware selector encodings.
- `MUX_ENUM_CTRL_DECL*`, `WIDGETS`, `TX_WIDGETS`, and route macros: generate the many DAPM mux widgets and routes.
- `struct tegra_ahub_soc_data`: selected component, DAI table, regmap config, per-part masks, register count, and partition stride.
- Regmap writeable callbacks: constrain writes to valid XBAR RX route registers for each SoC generation.
- Runtime PM callbacks: manage AHUB clock and regcache state.

## Control Flow
Probe selects SoC data from the compatible string, obtains the `ahub` clock, maps the XBAR register range, initializes regmap in cache-only mode, registers the ASoC component with SoC-specific DAPM widgets/routes and DAIs, enables runtime PM, and populates child platform devices under the AHUB node.

When a mux control is read, the get callback scans each XBAR partition register for the selected sink, masks invalid bits, finds the set bit, converts it to the logical mux value, and returns the matching enum item. When a mux control is changed, the put callback converts the enum value to a partition index and one-hot bit value, prepares updates for every partition, and calls DAPM mux update logic for each changed register.

Runtime resume enables the AHUB clock and syncs cached XBAR route registers. Runtime suspend marks the regcache dirty, switches to cache-only mode, and disables the AHUB clock.

## Dependencies
- ALSA SoC DAPM widgets, routes, DAIs, and enum controls.
- Linux regmap with flat cache.
- Runtime PM and common clock framework.
- Device tree child population for AHUB subdevices.
- Register and macro definitions from `tegra210_ahub.h`.

## Integration Points
- Registers platform driver `tegra210-ahub` for `nvidia,tegra210-ahub`, `nvidia,tegra186-ahub`, `nvidia,tegra234-ahub`, and `nvidia,tegra264-ahub`.
- Provides the XBAR-side DAIs that child modules such as ADMAIF, I2S, DMIC, AMX, and ADX reference in their routes.
- `of_platform_populate` instantiates AHUB children so the individual audio block drivers can bind under the crossbar.
- DAPM route strings define the user-visible mixer names that machine drivers and user-space controls use to connect audio paths.

## Risks
- The file is declaration-heavy and route names must match DAI/widget names across many other Tegra audio drivers; a spelling mismatch silently breaks DAPM paths.
- Wide mux values encode a 1-based bit position across register partitions; off-by-one errors would route to the wrong source.
- Regmap writeability masks must stay aligned with the mux text/value arrays and hardware register ranges.
- The put callback can issue multiple DAPM updates for one logical mux change; all partition masks must be correct to clear stale bits.
- Tegra234 reuses Tegra186 DAI/regmap data but has some distinct widget declarations, making SoC table selection important.

## Test/Build Signals
- Build signals include compilation of the large generated widget/control/route tables and OF match data.
- Probe should show successful AHUB clock lookup, regmap init, component registration, and child population.
- Runtime route tests should switch representative muxes across partition 0 and higher partitions, then verify DAPM paths and register values.
- Failure signals include AHUB clock enable errors, regmap initialization failures, component registration failures, and child population errors.
