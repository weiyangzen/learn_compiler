# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-common.h

## Purpose
Provides the shared MT8186 AFE driver contract: memif IDs, DAI IDs, IRQ IDs, protocol constants, stream aliases, MCLK IDs, private platform state, and cross-file function declarations.

## Important APIs/Data Structures
- Combined enum assigns `MT8186_MEMIF_*` IDs first, then DAI IDs from `MT8186_DAI_ADDA` through hostless DAIs, ending at `MT8186_DAI_NUM`.
- Stream role aliases identify primary, fast, deep, VOIP, mmap, record, echo reference, and barge-in memifs.
- IRQ enum defines `MT8186_IRQ_0` through `MT8186_IRQ_26`.
- Protocol enums cover MCU/DSP IRQ direction and MTKAIF protocol variants.
- `struct mt8186_afe_private` stores clocks, clk lookups, syscon regmaps, IRQ counters, xrun flags, DAI on/private arrays, MTKAIF calibration/configuration state, and MCK rates.
- Function declarations cover every sub-DAI registration callback, rate transforms, misc controls, I2S sharing, and DAI-private allocation.

## Control Flow
This header defines IDs and state used by the control flow in sibling C files. Probe allocates `mt8186_afe_private`, then individual DAI registration functions attach data to `dai_priv[]`; runtime paths later read those IDs and state to program registers, route DAPM widgets, and manage clocks.

## Dependencies
- Includes ALSA SoC, list, regmap, `mt8186-reg.h`, and the common MediaTek base AFE header.
- Assumes `MT8186_MEMIF_NUM` equals the number of memif data entries and that DAI IDs fit the `dai_on` and `dai_priv` arrays.
- Depends on forward declarations for ALSA PCM, IRQ data, and clocks.

## Integration Points
- It is the common include for MT8186 PCM, clock, GPIO, control, ADDA, and other DAI modules.
- ID values are used in DAI driver tables, memif arrays, IRQ mappings, DAPM routes, and GPIO requests.
- The private-state struct is the shared storage area behind `afe->platform_priv`.

## Risks
- ID ordering is a hidden contract across many tables; inserting an ID in the wrong place can corrupt memif indexing or DAI-private lookup.
- `dai_priv[]` stores `void *`, so type safety is enforced only by each DAI's ID discipline.
- MTKAIF calibration fields must be initialized consistently before ADDA routes rely on them.

## Test/Build Signals
- Build signal is that all MT8186 objects agree on declarations and enum names.
- Runtime signal is successful probe with all DAI registration callbacks and no out-of-bounds memif, IRQ, or DAI table use.
- Functional signals include correct routing for named stream aliases and stable behavior across ADDA, hostless, and memif paths.
