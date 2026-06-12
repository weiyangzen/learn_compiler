# Research: sources/linux/sound/isa/cs423x/Makefile

## Purpose
This Makefile declares the kbuild composition for the ALSA CS4231 and CS4236 ISA driver modules.

## Important APIs and Data Structures
The build variables are `snd-cs4231-y := cs4231.o` and `snd-cs4236-y := cs4236.o cs4236_lib.o`. The module targets are gated by `obj-$(CONFIG_SND_CS4231)` and `obj-$(CONFIG_SND_CS4236)`.

## Control Flow
There is no runtime control flow. At build time, enabling `CONFIG_SND_CS4231` links `cs4231.o` into `snd-cs4231.o`; enabling `CONFIG_SND_CS4236` links the card driver and its low-level library into `snd-cs4236.o`.

## Dependencies
The Makefile depends on kbuild object naming and on `cs4236.o` resolving functions implemented in `cs4236_lib.o`, such as CS4236 creation, PCM, and mixer helpers.

## Integration Points
This file is the build-system integration point between Kconfig symbols and the two Crystal/Cirrus ISA driver modules.

## Risks
The CS4236 module requires both `cs4236.o` and `cs4236_lib.o`; dropping either object would cause missing symbols or missing card registration. The CS4231 module is standalone over the shared WSS core.

## Test and Build Signals
The expected build signal is `snd-cs4231.o` from `cs4231.o` when `CONFIG_SND_CS4231` is enabled, and `snd-cs4236.o` from `cs4236.o cs4236_lib.o` when `CONFIG_SND_CS4236` is enabled.
