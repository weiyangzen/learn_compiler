# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.h

## Purpose
This header defines the OMAP4 HDMI core register map, local enums, configuration structures, and public function prototypes used by `hdmi4_core.c` and the HDMI output driver. It is the hardware contract for the OMAP4-style HDMI system, DDC, and AV sub-blocks.

## Important APIs/data structures
The file exposes register offset macros for core system registers, DDC registers, and AV/audio/infoframe packet registers. Important enums describe input bus width, dither/truncation mode, deep color packet enable, packet mode, TMDS clock multiplier, packet enable/repeat bits, and I2S input options. Public structures are `struct hdmi_core_video_config` and `struct hdmi_core_packet_enable_repeat`. Prototypes cover EDID reading, video configuration, register dump, resource init, and audio config/start/stop.

## Control flow
The header has no executable control flow. It shapes the control flow in `hdmi4_core.c`: register macros feed `REG_FLD_MOD()` and `hdmi_write_reg()` calls; enums constrain values written to core video and audio fields; prototypes let the surrounding HDMI driver call init, configure, EDID, dump, and audio operations.

## Dependencies
It includes `hdmi.h`, which supplies shared HDMI types such as `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, and audio-related structures/enums. Consumers also need platform device and seq_file declarations through their C-file includes.

## Integration points
This header is included by `hdmi4_core.c` and any OMAP4 HDMI driver code that calls the core helper functions. The register constants align with `hdmi_wp.c` wrapper helpers and shared HDMI register access macros. The audio prototypes integrate with OMAP HDMI audio operations that pass `struct omap_dss_audio`.

## Risks
Because this file is a raw register map, incorrect offsets or bit value enums can silently corrupt hardware programming. Several names encode legacy or misspelled terms, such as `HDMI_DEEPCOLORPACKECTDISABLE` and `op_dither_truc`; renaming them would require coordinated source changes. The AV sub-block offseting assumes `hdmi4_core.c` adds the `HDMI_CORE_AV` base before using AV macros.

## Test/build signals
Compile-time users should fail quickly if prototypes or enum names drift. Runtime validation is indirect: OMAP4 EDID reads, video mode bring-up, infoframe transmission, and HDMI audio playback exercise these definitions. Debugfs core dumps are also a practical signal that offsets match readable registers.
