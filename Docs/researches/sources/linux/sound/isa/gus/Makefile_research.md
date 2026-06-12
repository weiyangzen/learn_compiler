# Research: sources/linux/sound/isa/gus/Makefile

## Purpose

This Makefile defines the ALSA Gravis UltraSound build targets. It separates the reusable GF1/GUS library from board-specific modules for GUS Classic, GUS Extreme, GUS MAX, InterWave, and InterWave STB.

## Important APIs/Data Structures

- `snd-gus-lib-y` lists the shared GF1 implementation objects: core creation, I/O, IRQ, timers, memory, proc memory, DRAM access, DMA, volume math, PCM, mixer, UART, and reset.
- `snd-gusclassic-y`, `snd-gusextreme-y`, `snd-gusmax-y`, `snd-interwave-y`, and `snd-interwave-stb-y` define board modules.
- `obj-$(CONFIG_...)` lines link each selected board module together with `snd-gus-lib.o`.

## Control Flow

Kbuild builds `snd-gus-lib.o` from the shared object list whenever any listed board driver is enabled. Each selected board target links its board object plus the shared library into loadable module outputs according to the matching Kconfig symbol.

## Dependencies

- Depends on Kbuild, ALSA ISA sound Kconfig, and all C files listed in the object variables.
- Board modules depend on exported symbols from the shared library, such as GF1 creation, initialization, interrupt handling, PCM, mixer, raw MIDI, DRAM, and memory allocation helpers.

## Integration Points

- Included by the parent ISA sound Makefile.
- Establishes the shared-library pattern used by the board drivers; board files do not each compile the shared GF1 sources.
- The `snd-interwave-stb-y := interwave-stb.o` target builds a wrapper that includes `interwave.c` with `SNDRV_STB` defined.

## Risks

- Omitting a shared object can produce link failures only for board modules that use that subsystem.
- Adding a new board without `snd-gus-lib.o` would miss exported GF1 helpers.
- Because `interwave-stb.c` includes `interwave.c`, adding `interwave.o` to that module would duplicate symbols and compile the wrong macro variant.

## Test/Build Signals

- Build each `CONFIG_SND_GUSCLASSIC`, `CONFIG_SND_GUSMAX`, `CONFIG_SND_GUSEXTREME`, `CONFIG_SND_INTERWAVE`, and `CONFIG_SND_INTERWAVE_STB` target.
- Confirm selected modules link against `snd-gus-lib.o`.
- Full build should catch missing exports or object-list omissions after changes to shared GF1 helpers.
