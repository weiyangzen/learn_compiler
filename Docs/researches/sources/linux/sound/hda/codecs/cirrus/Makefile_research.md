# Research: sources/linux/sound/hda/codecs/cirrus/Makefile

## Purpose

This Makefile maps Cirrus Logic HD-audio codec Kconfig symbols to kernel module objects. It declares the object composition for CS420x, CS421x, and CS8409 driver modules.

## Important APIs/Data Structures

- `snd-hda-codec-cs420x-y := cs420x.o`
- `snd-hda-codec-cs421x-y := cs421x.o`
- `snd-hda-codec-cs8409-y := cs8409.o cs8409-tables.o`
- `obj-$(CONFIG_SND_HDA_CODEC_CS420X) += snd-hda-codec-cs420x.o`
- `obj-$(CONFIG_SND_HDA_CODEC_CS421X) += snd-hda-codec-cs421x.o`
- `obj-$(CONFIG_SND_HDA_CODEC_CS8409) += snd-hda-codec-cs8409.o`

## Control Flow

There is no runtime flow. During the kernel build, Kbuild expands the `obj-$(CONFIG_...)` assignments according to Kconfig values and links each module from its `*-y` object list. CS8409 is the only multi-object module in this directory, combining runtime code with exported table data.

## Dependencies

- Depends on the Kconfig symbols defined in `sources/linux/sound/hda/codecs/cirrus/Kconfig`.
- Depends on Kbuild conventions for composite objects named with `*-y`.
- Source-level dependencies among objects are visible in `cs8409.c` and `cs8409-tables.c`, which both include `cs8409.h`.

## Integration Points

- Produces the loadable or built-in modules consumed by the HDA codec bus.
- Keeps CS8409 tables in the same module as the implementation so exported symbols such as `cs8409_fixups`, `cs8409_cs42l42_codec`, and `cs42l42_dac_volume_mixer` resolve internally.

## Risks

- Omitting `cs8409-tables.o` from `snd-hda-codec-cs8409-y` would leave `cs8409.c` with unresolved externs declared in `cs8409.h`.
- Object name mismatches with Kconfig symbols would silently skip codec driver builds.
- The Makefile does not express higher-level dependencies; it relies on Kconfig to select generic HDA and side-codec component support.

## Test/Build Signals

- `make M=sound/hda/codecs/cirrus` or an equivalent kernel build should produce `snd-hda-codec-cs420x`, `snd-hda-codec-cs421x`, and `snd-hda-codec-cs8409` according to enabled symbols.
- Link success for CS8409 verifies table and implementation objects are both included.
