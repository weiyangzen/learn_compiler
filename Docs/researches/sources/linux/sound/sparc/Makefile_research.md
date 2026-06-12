# Research: sources/linux/sound/sparc/Makefile

## Purpose

`Makefile` maps SPARC ALSA sound-driver Kconfig symbols to composite build objects for AMD7930, CS4231, and DBRI hardware.

## Important APIs/Data Structures

- `snd-sun-amd7930-y := amd7930.o`
- `snd-sun-cs4231-y := cs4231.o`
- `snd-sun-dbri-y := dbri.o`
- `obj-$(CONFIG_SND_SUN_*)` lines select each target.

## Control Flow

There is no runtime control flow. Kbuild compiles and links the selected single-object driver into its module or built-in target.

## Dependencies

The file depends on the symbols defined by `sound/sparc/Kconfig` and standard Kbuild behavior.

## Integration Points

This is the build connection from SPARC ALSA Kconfig options to their corresponding source files in the same directory.

## Risks

Each composite object contains one source file, so missing symbols are mostly framework dependencies rather than local link-order issues. Runtime integration with SBUS/Open Firmware resources is handled by the individual drivers.

## Test/Build Signals

Expected build outputs are `snd-sun-amd7930`, `snd-sun-cs4231`, and `snd-sun-dbri` when their respective `CONFIG_SND_SUN_*` symbols are enabled.
