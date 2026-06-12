# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-afe-common.h

## Purpose
`mt8188-afe-common.h` centralizes shared MT8188 AFE identifiers and private state used by the platform, clock, and DAI files. It defines the DAI id space, top clock-gate ids, IRQ ids, eTDM timing ids, MTKAIF state, and DAI registration prototypes.

## Important APIs and Data Structures
- The main DAI enum partitions ids into memory interfaces (`DL2`, `DL3`, `DL6`, `DL7`, `DL8`, `DL10`, `DL11`, `UL1`, `UL2`, `UL3`, `UL4`, `UL5`, `UL6`, `UL8`, `UL9`, `UL10`) and IO DAIs (`DL_SRC`, `DMIC_IN`, `DPTX`, eTDM endpoints, `PCM`, `UL_SRC`).
- `MT8188_TOP_CG_*` identifies top-level timing gates for A1SYS, A2SYS, and 26M timing.
- `MT8188_AFE_IRQ_*` enumerates platform IRQ channels used by memifs.
- `MT8188_ETDM_*_1X_EN` and `MT8188_ETDM_IN*_NX_EN` define special eTDM timing selectors reused by memif and IRQ rate logic.
- `struct mtk_dai_memif_irq_priv` caches ASYS timing selection for IRQ controls.
- `struct mtkaif_param` stores ADDA MTKAIF calibration and DMIC mode data.
- `struct mt8188_afe_private` owns clock handles, audsys lookup handles, topckgen regmap, runtime-PM register-control bypass, AFE spinlock, IRQ timing cache, MTKAIF state, and per-DAI private pointers.
- `MT8188_SOC_ENUM_EXT()` wraps ALSA control initialization with a DAI/IRQ id stored in `.device`.

## Control Flow
This header defines shared state rather than executing logic. Probe allocates `struct mt8188_afe_private`, clock init fills `clk` and `lookup`, memif/DAI registration functions allocate entries in `dai_priv`, and runtime paths later read those cached structures from DAI ops, DAPM events, and control callbacks.

## Dependencies
It includes Linux list/regmap headers, ALSA SoC definitions, and the common MediaTek AFE base header. The DAI id values depend on every MT8188 DAI file using the same enum indexes for `snd_soc_dai_driver::id`, `afe->memif[]`, and `afe_priv->dai_priv[]`.

## Integration Points
Every listed MT8188 ASoC source file includes or relies on this header. `mt8188-afe-pcm.c` exports `mt8188_afe_fs_timing()` and calls the DAI registration callbacks declared here. ADDA, DMIC, eTDM, and PCM interface modules use the shared ids to place their private data in `afe_priv->dai_priv`.

## Risks
- The single DAI id namespace mixes memif indexes and IO indexes; array sizing and id checks must be kept consistent to avoid out-of-bounds `dai_priv` access.
- `dai_priv` is untyped `void *`, so each user must index with the correct DAI id and cast to the correct private type.
- Conditional use of `topckgen` and MTKAIF calibration state means platform data and optional codec support must agree with the compiled configuration.

## Test and Build Signals
Builds will catch missing DAI registration prototypes and conflicting ids only indirectly. Runtime probe, DAI registration, and ALSA control enumeration are better signals: wrong ids usually appear as failed registration, NULL `dai_priv` dereferences, broken DAPM routes, or incorrect memif/IRQ behavior during stream start.
