# Research: sources/linux/sound/soc/samsung/Makefile

## Purpose
This Makefile maps Samsung ASoC Kconfig symbols to built objects. It groups controller drivers, DMA glue, IDMA support, and board machine drivers into module/object names.

## Important APIs/data structures
Object aggregations include `snd-soc-s3c-dma-y := dmaengine.o`, `snd-soc-idma-y := idma.o`, `snd-soc-samsung-spdif-y := spdif.o`, `snd-soc-pcm-y := pcm.o`, and `snd-soc-i2s-y := i2s.o`. Machine object aggregations map one source file each to module names such as `snd-soc-smdk-wm8994`, `snd-soc-snow`, `snd-soc-bells`, `snd-soc-odroid`, `snd-soc-arndale`, `snd-soc-aries-wm8994`, and `snd-soc-midas-wm1811`.

## Control flow
There is no runtime control flow. Build flow follows `obj-$(CONFIG_...)` lines: enabling a symbol includes the corresponding module or built-in object in the kernel build.

## Dependencies
The Makefile depends on symbols defined in the Samsung Kconfig and, for `tm2_wm5110.o`, a file not in this work item but referenced by the build. It also depends on the kernel build system's `obj-y`/`obj-m` machinery.

## Integration points
It links the controller and machine sources into the broader ASoC build. Machine drivers depend on controller object names matching CPU/platform component strings used in DAI links, such as `samsung-i2s.0`, `samsung-i2s-sec`, `samsung-pcm.0`, and `samsung-spdif`.

## Risks
Build coverage can include machine drivers with hard-coded platform names that are not useful outside legacy boards. The IDMA object is tied to `CONFIG_SND_SAMSUNG_I2S`, so any compile issue in `idma.c` can affect I2S builds even when a board does not use internal DMA.

## Test/build signals
Primary signals are successful `make M=sound/soc/samsung` style builds or full kernel builds for each selected `CONFIG_SND_*` symbol. Linker errors reveal missing source files, missing exports, or codec/controller dependency mismatches.
