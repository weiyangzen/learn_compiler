# Research: sources/linux/sound/soc/tegra/tegra210_adx.h

## Purpose
This header defines the Tegra ADX demultiplexer register offsets, bit fields, map RAM sizing, channel limits, DAI indexes, and driver state structures used by `tegra210_adx.c`.

## Important APIs/Data Structures
- Register constants for RX status/interrupt/CIF, TX status/interrupt/CIF, global enable/reset/clock/status/control, byte enable registers, and map RAM control/data.
- Tegra264-specific offsets for CYA and shifted map RAM control/data registers.
- Map RAM control bits for sequential access, address initialization, and write mode.
- Soft-reset bit definitions.
- `TEGRA210_ADX_RAM_DEPTH`, `TEGRA264_ADX_RAM_DEPTH`, byte-mask counts, and max channel counts.
- `TEGRA_ADX_IN_DAI_ID`: index used by probe to update the input DAI channel maximum.
- `struct tegra210_adx_soc_data` and `struct tegra210_adx`: static SoC contract and runtime state.

## Control Flow
The header does not execute code. It supplies the constants used to decide which registers are valid through regmap, where to write map RAM and byte enable masks, how many cached map words to allocate, and which DAI entry should be adjusted at probe time.

## Dependencies
- Consumed by the ADX C implementation along with Linux regmap and ALSA SoC headers.
- The `struct snd_kcontrol_new` and `struct regmap_config` pointers in `struct tegra210_adx_soc_data` depend on ASoC and regmap type definitions from the C file includes.

## Integration Points
- The map RAM layout encodes byte remapping between one ADX input stream and four output streams.
- Tegra264 offset constants allow the same implementation to support the shifted CYA/map-RAM layout.
- Channel maximum constants control CIF programming and DAI capabilities.

## Risks
- Register offsets overlap differently between Tegra210 and Tegra264; using the wrong `cya_offset` or regmap config will program map RAM through the wrong address.
- `TEGRA_ADX_IN_DAI_ID` must match the static DAI array ordering in the C file.
- Byte-mask count and RAM depth must match the number of exposed byte-map controls, or controls can refer to unallocated shadow storage.

## Test/Build Signals
- Build validates all register constants through regmap switch ranges and default tables.
- Runtime validation should exercise byte map programming across the maximum control index for Tegra210 and Tegra264.
- Register traces should show sequential writes to CFG RAM control/data followed by byte-enable register writes on resume.
