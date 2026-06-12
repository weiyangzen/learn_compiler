# Research: sources/linux/sound/hda/codecs/side-codecs/Makefile

## Purpose
This Makefile maps HDA side-codec Kconfig symbols to kernel objects and modules. It defines the composite objects for Cirrus helper code, CS35L41, CS35L56, TAS2781, side-codec component support, and the Cirrus KUnit test.

## Important APIs/Data Structures
Important object variables include `snd-hda-cirrus-scodec-y`, `snd-hda-cirrus-scodec-test-y`, `snd-hda-scodec-cs35l41-y`, `snd-hda-scodec-cs35l41-i2c-y`, `snd-hda-scodec-cs35l41-spi-y`, `snd-hda-scodec-cs35l56-y`, `snd-hda-scodec-component-y`, and TAS2781 equivalents. `obj-$(CONFIG_...)` lines connect each Kconfig symbol to the corresponding composite object.

## Control Flow
The kernel build system evaluates the selected `CONFIG_SND_HDA_*` symbols and includes the matching `obj-*` targets. Core driver objects are split from bus frontend objects: for example, CS35L41 core logic builds as `snd-hda-scodec-cs35l41.o`, while I2C and SPI frontends build separately. A local include path is added through `subdir-ccflags-y += -I$(src)/../../common`.

## Dependencies
The file depends on the Kbuild infrastructure and the Kconfig symbols from `side-codecs/Kconfig`. Some listed composite objects reference files outside the user's requested source list, such as CS35L41 property and bus frontend files, CS35L56 files, TAS2781 files, and `hda_component.o`.

## Integration Points
This file is the build integration point for all side-codec modules under `sources/linux/sound/hda/codecs/side-codecs`. It connects source files such as `cirrus_scodec.c`, `cirrus_scodec_test.c`, and `cs35l41_hda.c` to their module names and selected configuration symbols.

## Risks
Object lists must stay synchronized with Kconfig symbol names and exported namespaces. Missing a core object in a composite module can lead to unresolved symbols in bus drivers; adding a file without the correct Kconfig selection can unexpectedly pull in firmware or ASoC dependencies. The include path affects every compilation unit in this directory.

## Test/Build Signals
Build signals include successful `make` coverage for modular and built-in combinations of Cirrus helper, CS35L41, CS35L56, TAS2781, component, and KUnit options. Linker errors are the main signal of stale object lists or missing selected dependencies.
