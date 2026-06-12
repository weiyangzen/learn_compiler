# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-control.c

## Purpose
Implements MT8186 sample-rate code translation and DAI-private allocation helpers. The translation functions convert ALSA sample rates into hardware encoding values used by memif, IRQ, PCM, and TDM register fields.

## Important APIs/Data Structures
- Rate enums define hardware encodings for general AFE rates, PCM-only rates, TDM rates, and TDM relatch rates.
- `mt8186_general_rate_transform()` maps common PCM rates from 8 kHz through 384 kHz, including 260 kHz, to general AFE mode values.
- `tdm_rate_transform()` maps TDM-specific rates, including 64/128/256 kHz.
- `pcm_rate_transform()` limits PCM DAI encodings to 8/16/32/48 kHz.
- `mt8186_tdm_relatch_rate_transform()` provides the separate TDM relatch encoding table.
- `mt8186_rate_transform()` dispatches to PCM, TDM, or general conversion based on DAI ID.
- `mt8186_dai_set_priv()` allocates per-DAI private data and stores it in `afe_priv->dai_priv[id]`.

## Control Flow
Runtime callers pass an ALSA rate and a DAI or memif ID. The dispatcher chooses a specialized transform for PCM and TDM input; all other blocks use the general table. Unsupported rates log an error and fall back to 48 kHz encoding. DAI registration code calls `mt8186_dai_set_priv()` to allocate persistent driver-managed private structures.

## Dependencies
- Depends on `mt8186-afe-common.h` for DAI IDs and `struct mt8186_afe_private`.
- Uses ALSA/SoC device logging through `struct device`.
- Uses device-managed allocation through `devm_kzalloc()`.

## Integration Points
- Memif and IRQ setup in the PCM core use these transforms before programming sample-rate fields.
- ADDA and other DAI modules can use DAI-private storage created by `mt8186_dai_set_priv()`.
- TDM-specific code uses the relatch transform for register programming where relatch encoding differs from normal rate encoding.

## Risks
- Fallback to 48 kHz encoding keeps control flow alive but can hide unsupported-rate bugs until audio is distorted or timed incorrectly.
- `mt8186_dai_set_priv()` does not validate `id` or `priv_size`, so callers must pass IDs within `MT8186_DAI_NUM`.
- The rate tables are duplicated by hardware block; adding a rate to ALSA capabilities without adding the matching transform can misprogram hardware.

## Test/Build Signals
- Build signal is successful compilation with exported function declarations in the common header.
- Unit-like validation can check each advertised rate maps to a non-default hardware encoding for its DAI type.
- Runtime signal is correct sample-rate playback/capture for general, PCM, and TDM paths, with no invalid-rate error logs during supported use.
