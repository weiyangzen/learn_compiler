# Research: sources/linux/sound/soc/intel/atom/Makefile

## Purpose
This Makefile builds the Intel Atom HiFi2 ASoC platform support aggregate and descends into the SST DSP driver directory.

## Important APIs/Data Structures
The aggregate object `snd-soc-sst-atom-hifi2-platform-y` consists of `sst-mfld-platform-pcm.o`, `sst-mfld-platform-compress.o`, and `sst-atom-controls.o`. `obj-$(CONFIG_SND_SST_ATOM_HIFI2_PLATFORM)` includes both the aggregate object and the `sst/` subdirectory.

## Control Flow
When `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM` is enabled, Kbuild links the three platform/control objects into `snd-soc-sst-atom-hifi2-platform.o` and also builds the nested SST DSP driver.

## Dependencies
It depends on the Atom HiFi2 Kconfig symbol from `intel/Kconfig` and on source files in the `atom/` and `atom/sst/` directories.

## Integration Points
The aggregate provides PCM, compressed audio, and control support, while the nested `sst/` directory supplies DSP/IPC/firmware functionality used by the platform.

## Risks
The same config symbol controls both the platform aggregate and DSP subdirectory, so partial builds are not represented here. Rename or split changes must update both assignments.

## Test/Build Signals
With `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM=m` or `y`, Kbuild should create `snd-soc-sst-atom-hifi2-platform` and traverse `sound/soc/intel/atom/sst/`.
