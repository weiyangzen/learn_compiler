# Research: sources/linux/sound/pci/au88x0/Makefile

## Purpose

This Makefile wires the three Aureal Vortex ALSA PCI variants into the kernel build. Each variant is built as a separate object target from its wrapper translation unit.

## Important APIs and Data Structures

The build variables are `snd-au8810-y`, `snd-au8820-y`, and `snd-au8830-y`, each pointing at the corresponding `.o`. The object selections are gated by `CONFIG_SND_AU8810`, `CONFIG_SND_AU8820`, and `CONFIG_SND_AU8830`.

## Control Flow

There is no runtime control flow. At build time, Kbuild includes the selected `snd-au88xx.o` module object when the matching configuration symbol is enabled. The wrapper C files then include common implementation files directly, producing chip-specific compiled variants.

## Dependencies

The Makefile depends on Kbuild conventions and on the wrapper files `au8810.c`, `au8820.c`, and `au8830.c`. Those wrappers include the shared `au88x0*.c` implementation files and chip-specific register headers.

## Integration Points

This is the build integration point between ALSA PCI Kconfig symbols and the Vortex source tree. It keeps each chip variant as a separately named module/object while sharing most source text through inclusion.

## Risks

Because common implementation files are included by wrapper C files rather than compiled independently, build flags and chip macros must be set before inclusion. Adding a common object directly here would likely create duplicate definitions or lose chip-specific macro specialization.

## Test and Build Signals

Build signals include successful compilation for each enabled config symbol individually and in combinations. The generated modules should expose the correct PCI device table and `CARD_NAME` strings for AU8810, AU8820, and AU8830.
