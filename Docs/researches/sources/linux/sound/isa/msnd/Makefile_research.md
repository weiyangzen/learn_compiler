# Research: sources/linux/sound/isa/msnd/Makefile

## Purpose

This Makefile defines the ALSA build targets for Turtle Beach MultiSound (`msnd`) ISA drivers. It separates shared MSND support from Pinnacle and Classic board modules.

## Important APIs/Data Structures

- `snd-msnd-lib-y := msnd.o msnd_pinnacle_mixer.o` defines shared support objects.
- `snd-msnd-pinnacle-y := msnd_pinnacle.o` defines the Pinnacle board module object list.
- `snd-msnd-classic-y := msnd_classic.o` defines the Classic board module object list.
- `obj-$(CONFIG_SND_MSND_PINNACLE)` and `obj-$(CONFIG_SND_MSND_CLASSIC)` connect Kconfig selections to module builds with the shared library.

## Control Flow

Kbuild evaluates the MSND Kconfig symbols. Enabling the Pinnacle driver builds `snd-msnd-pinnacle.o` together with `snd-msnd-lib.o`; enabling the Classic driver builds `snd-msnd-classic.o` together with the same shared library.

## Dependencies

- Depends on the parent ISA sound Kbuild hierarchy and the `CONFIG_SND_MSND_*` symbols.
- Shared-library objects are expected to provide code used by both board modules.
- The actual runtime dependencies are in the C sources named here, but this work item only includes the Makefile.

## Integration Points

- Included from the parent ISA sound Makefile.
- Establishes module naming for `snd-msnd-pinnacle`, `snd-msnd-classic`, and shared `snd-msnd-lib`.
- Allows both board drivers to reuse shared MSND and Pinnacle mixer support objects.

## Risks

- If a board object is selected without `snd-msnd-lib.o`, link failures or missing shared behavior would result.
- The shared library includes `msnd_pinnacle_mixer.o`, so changes there can affect Classic builds if the object is linked for both.
- Kconfig symbol mismatches can silently skip module builds.

## Test/Build Signals

- Build `CONFIG_SND_MSND_PINNACLE` and `CONFIG_SND_MSND_CLASSIC` individually and together.
- Confirm each board module links with `snd-msnd-lib.o`.
- Link-time failures are the main signal for missing or renamed object files in this Makefile.
