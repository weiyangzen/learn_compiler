# Research: sources/linux/drivers/media/platform/Makefile

## Purpose
This Makefile routes the media platform driver subtree into the kernel build. It unconditionally descends into vendor subdirectories and conditionally builds two non-SoC-specific ancillary objects.

## Important APIs/Data Structures
The main build variables are `obj-y`, `obj-$(CONFIG_VIDEO_MEM2MEM_DEINTERLACE)`, and `obj-$(CONFIG_VIDEO_MUX)`. The file adds `allegro-dvt/` and `amlogic/` with other vendor directories, then maps ancillary Kconfig symbols to `m2m-deinterlace.o` and `video-mux.o`.

## Control Flow
Kbuild descends through every `obj-y += <dir>/` entry so that each child Makefile can decide whether to build objects based on its own symbols. The conditional object lines only add ancillary object files when their Kconfig options are enabled.

## Dependencies
This file depends on Kbuild semantics rather than C symbols. Its conditional lines depend on `CONFIG_VIDEO_MEM2MEM_DEINTERLACE` and `CONFIG_VIDEO_MUX`, while vendor subdirectories depend on their child Makefiles and Kconfig symbols.

## Integration Points
The `allegro-dvt/` entry reaches `drivers/media/platform/allegro-dvt/Makefile`, where `CONFIG_VIDEO_ALLEGRO_DVT` controls `allegro.o`. The `amlogic/` entry reaches `drivers/media/platform/amlogic/Makefile`, which descends into C3 ISP and other Amlogic media drivers.

## Risks
Because vendor directories are unconditional `obj-y` entries, child Makefiles must keep all actual object emission properly guarded. Alphabetical ordering is a local convention and review expectation. Incorrect conditional object names would fail late during Kbuild.

## Test/Build Signals
A platform media build should traverse this file without emitting objects for disabled drivers. Enabling `CONFIG_VIDEO_ALLEGRO_DVT=m` should result in `drivers/media/platform/allegro-dvt/allegro.o`; enabling `CONFIG_VIDEO_C3_ISP=m` should result in `drivers/media/platform/amlogic/c3/isp/c3-isp.o` through nested Makefiles.
