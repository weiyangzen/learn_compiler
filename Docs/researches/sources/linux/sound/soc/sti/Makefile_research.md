# Research: sources/linux/sound/soc/sti/Makefile

## Purpose
This Makefile builds the STI ASoC uniperipheral driver as one composite object.

## Important APIs/Data Structures
- `snd-soc-sti-y := sti_uniperif.o uniperif_player.o uniperif_reader.o` defines the composite object members.
- `obj-$(CONFIG_SND_SOC_STI) += snd-soc-sti.o` connects the composite object to Kconfig.

## Control Flow
When `CONFIG_SND_SOC_STI` is enabled, the kernel build system compiles the common uniperipheral driver, playback player logic, and capture reader logic into `snd-soc-sti.o`.

## Dependencies
Dependencies are inherited from `Kconfig`; this file has no conditional member selection.

## Integration Points
The composite layout matters because `sti_uniperif.c` calls `uni_player_init()` and `uni_reader_init()`, while player/reader files call common helper functions exported within the same module.

## Risks
All STI uniperipheral code is linked together even when a product uses only playback or only capture. Future file splits must preserve symbol availability between the common, player, and reader objects.

## Test/Build Signals
Build with `CONFIG_SND_SOC_STI=m` should produce a single `snd-soc-sti.ko` containing all three object members.
