# Research: sources/linux/sound/soc/sti/uniperif.h

## Purpose
`uniperif.h` is the shared register and type definition header for STI uniperipheral audio drivers. It provides a large set of MMIO access macros, hardware constants, type enums, runtime state structures, and common function prototypes used by the common, player, and reader implementations.

## Important APIs/Data Structures
- Register macros wrap `readl_relaxed()`/`writel_relaxed()` for reset, FIFO, interrupt status/mask/clear, channel status, config, control, I2S format, TDM enable, TDM frame reference, and TDM word positions.
- `enum uniperif_version`, `enum uniperif_type`, and `enum uniperif_state` encode hardware revision, logical endpoint type, and stream state.
- `struct uniperif` is the central runtime object with device/resources, clocks, IRQ lock, ALSA controls, IEC958 settings, DAI format, TDM slot data, and stream-specific DAI ops.
- `struct sti_uniperiph_dai` and `struct sti_uniperiph_data` connect `struct uniperif` to ASoC DAI and DMAengine data.
- `uni_tdm_hw` defines shared TDM hardware constraints.

## Control Flow
The C files manipulate hardware almost entirely through macros in this header. Common probe fills `struct uniperif`, player/reader initialization selects `uni->hw` and `uni->dai_ops`, DAI probe initializes DMA data, and stream operations use register macros to prepare, start, stop, and handle IRQs.

## Dependencies
The header depends on Linux regmap and ALSA DMAengine PCM headers. It assumes the including C file has access to ASoC, PCM, and device definitions required by the prototypes and embedded structures.

## Integration Points
This is the internal ABI of the STI audio module. It allows `sti_uniperif.c`, `uniperif_player.c`, and `uniperif_reader.c` to share one representation of the hardware and common helpers without separate source-specific headers.

## Risks
The macro-heavy register layer provides little type checking and can evaluate arguments multiple times. Some macros depend on the hardware `ver` field for offset behavior. Because `struct uniperif` stores both player-only and reader-only fields, incorrect type checks can configure irrelevant hardware paths. TDM helper prototypes expose slot/frame assumptions that all users must keep consistent.

## Test/Build Signals
Compile all STI objects together to catch macro/prototype drift. Runtime validation should focus on register writes for each hardware revision, TDM slot word-position programming, IEC958 controls, interrupt masks, and FIFO DMA address setup.
