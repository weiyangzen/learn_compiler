# Research: sources/linux/sound/virtio/Makefile

## Purpose
This Makefile defines how the VirtIO sound driver is built from its component objects.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_SND_VIRTIO)` to `virtio_snd.o` and lists the constituent objects in `virtio_snd-y`: card, channel map, control message, jack, control element, and PCM-related files.

## Control Flow
There is no runtime flow. Kbuild uses the `CONFIG_SND_VIRTIO` value to decide whether to compile and link `virtio_snd.o` built-in, as a module, or not at all.

## Dependencies
The object list depends on source files in the same directory, including PCM files outside this work item: `virtio_pcm.o`, `virtio_pcm_msg.o`, and `virtio_pcm_ops.o`.

## Integration Points
This file is the build integration point between Kconfig and the implementation. `virtio_card.c` provides module registration; other objects provide helper APIs referenced by that central file.

## Risks
Missing an object from `virtio_snd-y` would surface as unresolved symbols at link time. Adding feature-specific code without updating this list would prevent it from building. The reports in this work item do not cover the PCM files listed here but not assigned.

## Test/Build Signals
Build signals are successful `CONFIG_SND_VIRTIO=m` module link and built-in link. Incremental build should recompile modified component objects and relink `virtio_snd.o`.
