# Research: sources/linux/sound/pci/trident/Makefile

## Purpose

This Kbuild file defines the composite ALSA Trident PCI driver module for Trident 4DWave DX/NX and SiS SI7018 hardware.

## Important APIs/data structures

- `snd-trident-y` lists the objects linked into the composite driver: `trident.o`, `trident_main.o`, and `trident_memory.o`.
- `obj-$(CONFIG_SND_TRIDENT)` selects the final `snd-trident.o` module when the Trident ALSA Kconfig option is enabled.

## Control flow

Kbuild evaluates `CONFIG_SND_TRIDENT`. When enabled, it compiles the three listed source objects and links them as `snd-trident.o`. `trident.o` supplies module/PCI probe entry points, `trident_main.o` supplies hardware runtime operations, and `trident_memory.o` supplies NX TLB memory allocation helpers.

## Dependencies

The file depends on Linux Kbuild composite-object conventions and the `CONFIG_SND_TRIDENT` Kconfig symbol. The object list depends on cross-file symbols declared in `trident.h`, such as `snd_trident_create()`, PCM creation helpers, gameport creation, voice helpers, PM ops, and TLB allocation/free functions.

## Integration points

This Makefile is the build integration point that turns the split Trident implementation into one ALSA PCI module. It must remain aligned with exported and non-exported symbols shared between `trident.c`, `trident_main.c`, `trident_memory.c`, and `trident.h`.

## Risks

- Removing any listed object creates unresolved symbols because `trident.o` calls into `trident_main.o`, and `trident_main.o` calls into `trident_memory.o` for NX virtual-memory support.
- Adding new split source files under this directory would require updating `snd-trident-y`.
- There is no conditional object for gameport or PM here; those features are controlled by preprocessor guards inside `trident_main.c`.

## Test/build signals

- With `CONFIG_SND_TRIDENT=y` or `m`, build output should include `snd-trident.o` from all three object files.
- Link success confirms the module entry points, hardware helpers, and memory allocator symbols resolve.
- Disabled `CONFIG_SND_TRIDENT` should skip this module without trying to compile the composite object.
