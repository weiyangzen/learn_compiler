# Research: sources/linux/sound/soc/au1x/Makefile

## Purpose
This Makefile maps Au1x/Alchemy ASoC Kconfig symbols to module object names. It builds DMA engines, CPU DAI/controller drivers, and board machine drivers for the Au1x audio subsystem.

## Important APIs and Data Structures
- `snd-soc-au1xpsc-dbdma-y`, `snd-soc-au1xpsc-i2s-y`, and `snd-soc-au1xpsc-ac97-y` define PSC-era modules.
- `snd-soc-au1x-dma-y`, `snd-soc-au1x-ac97c-y`, and `snd-soc-au1x-i2sc-y` define older Au1000/Au1500/Au1100 modules.
- `snd-soc-db1000-y` and `snd-soc-db1200-y` define board machine modules.
- `obj-$(CONFIG_...)` lines connect each Kconfig symbol to the corresponding module.

## Control Flow
The kernel build system evaluates enabled `CONFIG_SND_SOC_*` symbols and includes the matching module object in the build. Each `*-y` aggregate currently contains one C object, so object naming mainly controls the final module name.

## Dependencies
This file depends on the symbols declared in the adjacent Kconfig and on the source files named in the object lists. Build success also depends on headers and platform symbols used by those source files.

## Integration Points
The file is the build bridge from Au1x Kconfig choices to concrete drivers: DBDMA (`dbdma2.o`), PSC I2S/AC97, legacy DMA, legacy AC97C/I2SC, and DB1000/DB1200 board support.

## Risks
Renaming a source file or Kconfig symbol without updating this Makefile breaks builds silently until that configuration is compiled. Since module names differ from source names, packaging or modprobe expectations need to match the generated `snd-soc-*` names.

## Test and Build Signals
Useful signals are `make M=sound/soc/au1x` or full kernel builds with each symbol enabled. Expected outputs include `snd-soc-au1xpsc-dbdma`, `snd-soc-au1xpsc-i2s`, `snd-soc-au1xpsc-ac97`, `snd-soc-au1x-dma`, `snd-soc-au1x-ac97c`, `snd-soc-au1x-i2sc`, `snd-soc-db1000`, and `snd-soc-db1200`.
