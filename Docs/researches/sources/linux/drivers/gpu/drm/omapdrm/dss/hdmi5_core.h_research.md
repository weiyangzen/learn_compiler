# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi5_core.h

## Purpose
This header defines the OMAP5 HDMI core register map, video packet mode enum, core video configuration structures, CSC coefficient table, and exported HDMI5 core/DDC/audio APIs.

## Important APIs/Data Structures
The register definitions cover identification, interrupt handler status/mute, video sampler, video packetizer, frame composer, PHY interrupt masks, audio registers, main controller, CSC, HDCP, CEC, and I2C master blocks. `enum hdmi_core_packet_mode` names pixel packet widths. `struct hdmi_core_vid_config` holds adjusted HDMI config, packet mode, data-enable polarity, vblank oscillator flag, and blanking counts. `struct csc_table` stores 3x4 color-space conversion coefficients. Exported APIs are DDC init/read/uninit, core dump, video configure, core init, and audio configure.

## Control Flow
There is no executable flow, but the definitions support the sequence implemented in `hdmi5_core.c`: map the core resource, initialize DDC when EDID is needed, mask interrupts, configure wrapper/core video, write CSC and infoframes, enable the video path, and optionally configure audio.

## Dependencies
The header includes `hdmi.h` for shared HDMI data structures and register helper dependencies. It declares functions using `platform_device`, `seq_file`, `hdmi_wp_data`, `hdmi_config`, `omap_dss_audio`, and `u32`, all supplied by shared headers included by the implementation or by `hdmi.h`.

## Integration Points
`hdmi5.c` includes this header to initialize core MMIO, configure display mode, read EDID, dump registers, and configure audio. `hdmi_wp.c` provides complementary wrapper programming, and `hdmi_common.c` provides ACR calculation used by the audio implementation.

## Risks
The file is a hardware register ABI. Offset mistakes can silently corrupt unrelated HDMI blocks. It duplicates some enum names with the HDMI4 header, so the headers are not intended to be included together casually. Bitfield meanings are carried by implementation comments rather than typed abstractions, so changes require datasheet-level care.

## Test/Build Signals
Build coverage is provided when HDMI5 support compiles and links against `hdmi5_core.c`. Runtime confirmation comes from successful HDMI video, EDID, audio, and register dump paths that exercise these offsets.
