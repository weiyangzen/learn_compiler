# Research: sources/linux/drivers/media/platform/allegro-dvt/Makefile

## Purpose
This Makefile defines how the Allegro DVT encoder driver is linked. It builds a single `allegro.o` module or built-in object from the core driver, mailbox serializer, and codec NAL/RBSP helpers.

## Important APIs/Data Structures
The key Kbuild variable is `allegro-objs`, which contains `allegro-core.o`, `allegro-mail.o`, `nal-rbsp.o`, `nal-h264.o`, and `nal-hevc.o`. `obj-$(CONFIG_VIDEO_ALLEGRO_DVT)` maps the Kconfig symbol to the final `allegro.o` target.

## Control Flow
Kbuild collects all objects listed in `allegro-objs` when `CONFIG_VIDEO_ALLEGRO_DVT` is enabled. The helper objects are linked into the same driver image, allowing `allegro-core.c` to call local mailbox and NAL conversion APIs.

## Dependencies
The Makefile depends on the Kconfig symbol set by `allegro-dvt/Kconfig`. Source-level dependencies include V4L2 mem2mem, vb2 DMA-contig, regmap, firmware loading, and the internal headers `allegro-mail.h`, `nal-rbsp.h`, `nal-h264.h`, and `nal-hevc.h`.

## Integration Points
This file is reached from `drivers/media/platform/Makefile`. It ties together firmware command encoding in `allegro-mail.c`, RBSP primitives in `nal-rbsp.c`, H.264 helpers in `nal-h264.c`, HEVC helpers in `nal-hevc.c`, and platform/V4L2 logic in `allegro-core.c`.

## Risks
Removing a helper from `allegro-objs` would cause unresolved symbols for SPS/PPS/VPS/filler generation or firmware mailbox encoding. Adding objects outside the guarded target would build code even when the driver is disabled.

## Test/Build Signals
An enabled Allegro configuration should produce exactly one final `allegro.o` target from five component objects. Link-time errors around `allegro_encode_mail`, `nal_h264_write_sps`, `nal_hevc_write_vps`, or `rbsp_*` would identify broken object membership.
