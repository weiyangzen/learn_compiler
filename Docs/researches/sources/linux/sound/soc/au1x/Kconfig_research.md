# Research: sources/linux/sound/soc/au1x/Kconfig

## Purpose
This Kconfig file defines the build-time configuration menu for Au1x/Alchemy ASoC audio support. It separates PSC plus DBDMA support for Au12xx/Au13xx/Au1550 from older Au1000/Au1500/Au1100 DMA and controller support, then adds board-level options for DB1000 and DB1200-family systems.

## Important APIs and Data Structures
- `SND_SOC_AU1XPSC` is the parent option for PSC audio plus descriptor-based DMA.
- `SND_SOC_AU1XPSC_I2S` and `SND_SOC_AU1XPSC_AC97` are subordinate DAI/controller options; AC97 selects AC97 bus and codec infrastructure.
- `SND_SOC_AU1XAUDIO` is the parent option for the older audio DMA/controller set.
- `SND_SOC_DB1000` and `SND_SOC_DB1200` select the needed CPU DAI, DMA, and codec drivers for supported evaluation boards.

## Control Flow
Kconfig evaluation exposes user-visible parent and board options, while hidden tristate controller options are selected by board/platform choices. Board options pull in codec and bus dependencies so the Makefile can compile matching objects when the symbols are enabled.

## Dependencies
The parent SoC options depend on `MIPS_ALCHEMY`. AC97 controller options select `AC97_BUS`, `SND_AC97_CODEC`, and `SND_SOC_AC97_BUS`. DB1200 additionally selects WM9712 and WM8731 I2C codec support.

## Integration Points
This file integrates with `sources/linux/sound/soc/au1x/Makefile`, which maps these symbols to object files. It also constrains which machine drivers can be built for DB1000/DB1200 platforms.

## Risks
Several controller symbols are hidden and rely on machine options or platform Kconfig elsewhere to select them. Missing codec selections would produce unresolved machine links. Because DB1200 selects both AC97 and I2S paths, builds may include more drivers than a single board mode uses.

## Test and Build Signals
Validation is primarily configuration/build based: enabling `SND_SOC_DB1000` or `SND_SOC_DB1200` should select the expected controller, DMA, and codec symbols, and `MIPS_ALCHEMY` gating should hide the menu on unrelated architectures.
