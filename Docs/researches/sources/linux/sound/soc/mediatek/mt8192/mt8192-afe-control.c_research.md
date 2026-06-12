# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-control.c

## Purpose

This file provides shared non-DAI-specific control helpers for the MT8192 AFE driver. Its main responsibilities are translating PCM sample rates into MT8192 hardware rate codes and allocating private data blobs for DAI modules.

## Important APIs/Data Structures

The file defines internal enums for three rate-code spaces: general AFE rates, DAI memif rates, and PCM interface rates. `mt8192_general_rate_transform()` covers common rates from 8 kHz through 384 kHz, including 44.1 kHz and 48 kHz families. `dai_memif_rate_transform()` supports the restricted DAI memory-interface set of 8, 16, 32, and 48 kHz. `pcm_rate_transform()` supports the PCM interface rate codes for the same four rates.

The public `mt8192_rate_transform()` dispatches to the specialized transforms for `MT8192_MEMIF_DAI`, `MT8192_MEMIF_MOD_DAI`, `MT8192_DAI_PCM_1`, and `MT8192_DAI_PCM_2`, and otherwise uses the general transform. `mt8192_dai_set_priv()` allocates and optionally initializes a private data block, then stores it in `afe_priv->dai_priv[id]`.

## Control Flow

Rate conversion is a switch-based lookup with warning-and-fallback behavior. Unsupported general rates fall back to 48 kHz; unsupported DAI memif rates fall back to 16 kHz; unsupported PCM rates fall back to 32 kHz. DAI private allocation uses `devm_kzalloc()`, copies caller-provided initial data when non-NULL, and publishes the pointer for later DAI callbacks.

## Dependencies

The file depends on `mt8192-afe-common.h` for DAI and memif IDs, `struct mt8192_afe_private`, and device-managed allocation. It uses kernel logging through the `struct device` pointer passed into the rate functions.

## Integration Points

`mt8192-afe-pcm.c` calls the transform helpers from memif, IRQ, and DAI rate hooks. `mt8192-dai-adda.c`, `mt8192-dai-i2s.c`, `mt8192-dai-pcm.c`, and `mt8192-dai-tdm.c` use `mt8192_rate_transform()` or `mt8192_general_rate_transform()` to program register rate fields. I2S and TDM registration use `mt8192_dai_set_priv()` or compatible storage patterns to make per-DAI state available during DAPM and ops callbacks.

## Risks

Fallback rate codes make invalid configuration survivable but can hide caller mistakes and produce mismatched stream timing. The dispatch in `mt8192_rate_transform()` depends on stable DAI/memif IDs. `mt8192_dai_set_priv()` does not validate `id` against `MT8192_DAI_NUM`, so callers must pass bounded IDs.

## Test/Build Signals

Build coverage validates the shared prototypes and ID names. Runtime validation should exercise supported rates on memif, PCM, ADDA, I2S, and TDM paths. Warnings from the transform functions are strong indicators of unsupported rate requests or an incorrect DAI ID being passed into the shared transform.
