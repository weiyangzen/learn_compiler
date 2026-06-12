# Research: sources/linux/sound/soc/rockchip/Makefile

## Purpose
This Makefile maps Rockchip ASoC Kconfig symbols to module object names and source files.

## Important APIs/Data Structures
Composite object variables include `snd-soc-rockchip-i2s-y`, `snd-soc-rockchip-i2s-tdm-y`, `snd-soc-rockchip-pdm-y`, `snd-soc-rockchip-sai-y`, `snd-soc-rockchip-spdif-y`, and machine-driver composites such as `snd-soc-rockchip-max98090-y`. `obj-$(CONFIG_...)` lines add each composite to the kernel build.

## Control Flow
There is no runtime control flow. Kbuild expands enabled `CONFIG_SND_SOC_*` values to compile the appropriate `.o` file into the built-in image or a module.

## Dependencies
The Makefile depends on the Kconfig symbols declared in the sibling Kconfig file. It references controller sources `rockchip_i2s.o`, `rockchip_i2s_tdm.o`, `rockchip_pdm.o`, `rockchip_sai.o`, `rockchip_spdif.o`, and machine sources for MAX98090, RT5645, RK3288 HDMI/analog, and RK3399 GRU.

## Integration Points
This file is the bridge between selected Rockchip audio features and the source files in this directory. The module names it creates are the loadable-unit names users and dependency tooling see, such as `snd-soc-rockchip-i2s` and `snd-soc-rk3399-gru-sound`.

## Risks
Kconfig/Makefile mismatches would silently omit a selected driver or build an object for an undefined option. Renaming source files or symbols requires coordinated changes here. The file also includes SAI/SPDIF mappings outside this work item, so report consumers should not infer this subset is exhaustive.

## Test/Build Signals
For each listed `CONFIG_SND_SOC_*` symbol, `make M=sound/soc/rockchip` should compile the corresponding composite object. A quick static check is that every Kconfig symbol in this subset has a matching `obj-$(CONFIG_...)` line here.
