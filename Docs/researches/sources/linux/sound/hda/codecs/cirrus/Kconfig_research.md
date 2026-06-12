# Research: sources/linux/sound/hda/codecs/cirrus/Kconfig

## Purpose

This Kconfig file exposes build-time options for Cirrus Logic HD-audio codec drivers. It groups legacy CS420x, CS421x, and CS8409 bridge support under `SND_HDA_CODEC_CIRRUS` and controls whether each codec driver is built in, built as a module, or omitted.

## Important APIs/Data Structures

- `config SND_HDA_CODEC_CIRRUS`: top-level tristate label for Cirrus Logic HD-audio codec support.
- `config SND_HDA_CODEC_CS420X`: tristate for `cs420x.c`; hidden behind `EXPERT` for prompt visibility and selects `SND_HDA_GENERIC`.
- `config SND_HDA_CODEC_CS421X`: tristate for `cs421x.c`; hidden behind `EXPERT` and selects `SND_HDA_GENERIC`.
- `config SND_HDA_CODEC_CS8409`: tristate for the CS8409 HDA bridge; selects `SND_HDA_GENERIC` and `SND_HDA_SCODEC_COMPONENT`.
- Dependency guards prevent modular codec subdrivers when `SND_HDA=y` and the codec option is `m`.

## Control Flow

Kconfig evaluation flows from the top-level Cirrus option to individual codec symbols. The legacy CS420x and CS421x options are normally selected through the broader codec menu unless `EXPERT` exposes them directly. The CS8409 option additionally pulls in side-codec component support needed by the component-manager path in `cs8409.c`.

## Dependencies

- Depends on the surrounding ALSA HDA Kconfig hierarchy that defines `SND_HDA`, `SND_HDA_GENERIC`, `SND_HDA_SCODEC_COMPONENT`, and `EXPERT`.
- Feeds `sources/linux/sound/hda/codecs/cirrus/Makefile`, whose `obj-$(CONFIG_...)` lines map these symbols to module objects.

## Integration Points

- `SND_HDA_CODEC_CS420X` enables the CS4206/CS4207/CS4208 driver object.
- `SND_HDA_CODEC_CS421X` enables the CS4210/CS4213 driver object.
- `SND_HDA_CODEC_CS8409` enables the bridge driver object composed from `cs8409.o` and `cs8409-tables.o`.
- The `select SND_HDA_GENERIC` lines are required because all three drivers delegate auto-configuration, controls, PCM construction, stream power management, and jack handling to generic HDA helpers.

## Risks

- Missing `SND_HDA_SCODEC_COMPONENT` selection for CS8409 would break component-amplifier integration used by the CDB35L56 path.
- The built-in HDA core versus modular codec dependency guards are easy to overlook; invalid combinations can cause link or load-order problems.
- Because CS420x/CS421x prompts are hidden unless `EXPERT`, distribution configs may rely on broader selection behavior rather than direct user choice.

## Test/Build Signals

- Build coverage comes from compiling with each symbol as `y`, `m`, and unset where legal.
- Kconfig validation should confirm no invalid `SND_HDA=y` plus codec `m` combinations are allowed.
- The Makefile should emit the expected module objects for selected symbols.
