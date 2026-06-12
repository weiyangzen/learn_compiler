# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-common.h

## Purpose

This header is the shared MT8192 AFE contract. It defines memory-interface IDs, DAI IDs, IRQ IDs, MTKAIF protocol choices, MCLK IDs, the private platform state, and the registration/helper prototypes used by the MT8192 audio source files.

## Important APIs/Data Structures

The first enum defines `MT8192_MEMIF_*` IDs for playback and capture memory interfaces, followed by backend DAI IDs such as `MT8192_DAI_ADDA`, `MT8192_DAI_I2S_0`, `MT8192_DAI_PCM_1`, and `MT8192_DAI_TDM`. This ID space is central: it indexes `dai_on[]`, `dai_priv[]`, DAI driver IDs, GPIO request switches, and rate transform decisions.

The IRQ enum defines `MT8192_IRQ_0` through `MT8192_IRQ_26` plus `MT8192_IRQ_31` for TDM. MTKAIF protocol values distinguish protocol 1, protocol 2, and protocol 2 with phase clocking. `struct mt8192_afe_private` stores the clock array, syscon regmaps, runtime bypass flag, DAI state/private data, ADDA calibration and DMIC flags, and MCLK rates.

The public prototypes cover DAI registration, I2S sharing, rate transforms, and per-DAI private allocation.

## Control Flow

This header has no executable logic, but its IDs determine most switch statements and table indexing in the implementation files. During probe, `mt8192-afe-pcm.c` allocates `struct mt8192_afe_private`, then DAI registration functions populate `dai_priv[]` and add sub-DAIs keyed by these IDs.

## Dependencies

It includes Linux list and regmap headers, ASoC types, the shared MediaTek base AFE header, and MT8192 register definitions. The design assumes `MT8192_DAI_NUM` bounds all DAI-related arrays and `MT8192_MEMIF_NUM` bounds the memif tables.

## Integration Points

All listed C files integrate through this header. Clock code fills `clk`, `topckgen`, `apmixedsys`, and `infracfg`. Control code allocates `dai_priv`. GPIO and DAI modules use DAI IDs. PCM code uses memif and IRQ IDs to build ALSA front ends and interrupt routing.

## Risks

The mixed memif-plus-DAI enum creates a large shared numeric namespace. Reordering entries would break table initializers, route IDs, GPIO request handling, and rate transforms. The `dai_priv[]` entries are untyped `void *`, so each DAI file must cast only the slots it owns. Several fields represent hardware calibration state and must be initialized before DAPM events depend on them.

## Test/Build Signals

Build failures will reveal missing prototypes or enum names. Strong runtime signals include successful probe allocation, correct DAI registration count after `mtk_afe_combine_sub_dai()`, valid `dai_priv[]` lookups in I2S/TDM events, and correct rate encoding for all memif, PCM, and general audio paths.
