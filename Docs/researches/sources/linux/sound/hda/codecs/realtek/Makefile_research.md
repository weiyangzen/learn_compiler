# Research: sources/linux/sound/hda/codecs/realtek/Makefile

## Purpose
Maps Realtek HD-audio Kconfig symbols to the shared Realtek library object and individual ALC codec driver objects.

## Important APIs/Data Structures
- `subdir-ccflags-y += -I$(src)/../../common` adds the common codec include path.
- `snd-hda-codec-realtek-lib-y := realtek.o` defines the shared library composite.
- Per-codec composite variables map ALC codec modules to one C file each, such as `snd-hda-codec-alc260-y := alc260.o`.
- `obj-$(CONFIG_...)` entries add the selected library and per-codec composites to the build.

## Control Flow
There is no runtime control flow. Kbuild evaluates selected `CONFIG_SND_HDA_CODEC_*` symbols and includes matching objects in the kernel or module build.

## Dependencies
- Depends directly on symbols declared in the sibling `Kconfig`.
- The per-codec objects depend on `snd-hda-codec-realtek-lib.o` being selected by Kconfig.
- The common include path supports headers shared across HDA codec code.

## Integration Points
- Builds the source files in this directory into ALSA HDA codec modules.
- Integrates per-codec modules such as ALC260, ALC262, and ALC268 with the shared `realtek.o` implementation.

## Risks
- Adding a new Realtek codec requires synchronized Kconfig and Makefile entries.
- If a per-codec symbol fails to select the library, link errors can occur from unresolved Realtek helper symbols.
- Composite names must remain aligned with module naming expectations.

## Test/Build Signals
- Build signal: enabling `CONFIG_SND_HDA_CODEC_ALC260`, `ALC262`, or `ALC268` should compile `alc260.o`, `alc262.o`, or `alc268.o` into their respective `snd-hda-codec-*` modules.
- Link signal: enabled per-codec modules should resolve imports from `snd-hda-codec-realtek-lib.o`.
