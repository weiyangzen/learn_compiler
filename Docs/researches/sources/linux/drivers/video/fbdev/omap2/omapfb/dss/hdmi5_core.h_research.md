# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.h

## Purpose
This header defines the OMAP5/DRA7 HDMI core register map, video-core configuration structures, CSC coefficient structure, packet mode enum, and public prototypes for the OMAP5 HDMI core library.

## Important APIs/data structures
The register macros cover identification, interrupt handler, video sampler, video packetizer, frame composer, PHY interrupt mask, audio, main controller, CSC, HDCP, CEC, and I2C master blocks. `enum hdmi_core_packet_mode` defines packetizer pixel-depth modes. `struct hdmi_core_vid_config` packages a full `struct hdmi_config` plus packet mode and derived blanking/polarity fields. `struct csc_table` holds 3x4 color-space conversion coefficients. Public prototypes expose EDID, dump, video configure, core init, and audio config.

## Control flow
The header has no runtime flow. It defines the register names and data layout consumed by `hdmi5_core.c`; those definitions determine how EDID I2CM, frame composer, audio, CSC, and interrupt code write the hardware.

## Dependencies
It includes `hdmi.h` for shared HDMI and DSS types. The C implementation adds Linux I/O, DRM EDID, ALSA, seq_file, and platform device dependencies.

## Integration points
`hdmi5.c` includes this header to call the OMAP5 core library. The register definitions match hardware resources mapped by `"core"` in `hdmi5_core_init()`. The public API integrates with wrapper programming (`hdmi_wp_data`), display configuration (`hdmi_config`), debugfs (`seq_file`), and HDMI audio (`omap_dss_audio`).

## Risks
This file is a dense raw register contract; incorrect offsets can affect unrelated HDMI sub-blocks. Several macro ranges encode hardware-specific spacing, such as payload, SPD, audio channel, ACP, ISRC, GMD, and I2CM timing registers. `HDMI_CORE_I2CM_DATAI` uses uppercase `0X`, which is valid C but visually inconsistent. Structure fields mirror assumptions in `hdmi5_core.c`, including limited 24-bit packetizer and frame-composer setup.

## Test/build signals
Compile-time checks come from users of every macro and prototype. Runtime validation is indirect through OMAP5 HDMI enable, EDID reads, audio playback, and debugfs register dumps. Hardware register readouts in `hdmi5_core_dump()` are a useful signal that the offsets match the mapped HDMI core block.
