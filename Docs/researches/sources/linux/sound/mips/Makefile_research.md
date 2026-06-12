# Research: sources/linux/sound/mips/Makefile

## Purpose
This Makefile maps MIPS ALSA configuration symbols to the corresponding driver objects.

## Important APIs and Data Structures
The important Kbuild definitions are `snd-sgi-o2-y := sgio2audio.o ad1843.o`, `snd-sgi-hal2-y := hal2.o`, and conditional object additions for `CONFIG_SND_SGI_O2`, `CONFIG_SND_SGI_HAL2`, and `CONFIG_SND_N64`.

## Control Flow
When `CONFIG_SND_SGI_O2` is enabled, Kbuild links `sgio2audio.o` with the AD1843 codec helper into `snd-sgi-o2.o`. `CONFIG_SND_SGI_HAL2` builds `snd-sgi-hal2.o` from `hal2.o`. `CONFIG_SND_N64` builds `snd-n64.o` directly.

## Dependencies
The file depends on the local C sources named above and on the Kconfig symbols defined in the same directory's `Kconfig`. The SGI O2 entry depends on `ad1843.c` because the O2 driver calls AD1843 codec helper APIs.

## Integration Points
This file is the build bridge between MIPS sound Kconfig choices and the platform driver implementations. It determines the module/object names visible to the rest of the ALSA build.

## Risks
Wrong object grouping would break SGI O2 codec helper linkage or produce missing platform drivers. Because SGI HAL2 and N64 have different hardware paths, accidental object mixing would be visible as unresolved symbols or duplicate driver registrations.

## Test and Build Signals
Build checks should show `snd-sgi-o2.o` containing both `sgio2audio.o` and `ad1843.o`, `snd-sgi-hal2.o` containing `hal2.o`, and `snd-n64.o` built when selected. Link errors around `ad1843_*` are a strong signal that the O2 grouping is wrong.
