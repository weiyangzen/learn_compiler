# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi4_core.h

## Purpose
This header defines the OMAP4 HDMI core register map, small configuration enums, video/audio packet structures, and exported HDMI4 core entry points. It is a contract file for the HDMI4 implementation and for callers that need DDC, video configuration, core power, register dumping, and audio setup.

## Important APIs/Data Structures
Important constants include `HDMI_CORE_SYS_*` for system/video timing registers, `HDMI_CORE_DDC_*` for EDID/DDC access, and `HDMI_CORE_AV_*` for audio/video packet and infoframe registers. The data structures are `struct hdmi_core_video_config`, which captures bus width, dither/truncate mode, deep color packet enable, packet mode, HDMI/DVI mode, and clock multiplier, and `struct hdmi_core_packet_enable_repeat`, which controls packet enable/repeat flags for audio, AVI, generic, and control packets. Public APIs include `hdmi4_core_ddc_init()`, `hdmi4_core_ddc_read()`, `hdmi4_configure()`, `hdmi4_core_dump()`, `hdmi4_core_init()`, `hdmi4_core_enable()`, `hdmi4_core_disable()`, `hdmi4_core_powerdown_disable()`, and HDMI4 audio start/stop/configuration helpers.

## Control Flow
There is no executable control flow in this header, but it organizes how HDMI4 code should sequence hardware access: initialize/map core data, enable or power down the core, initialize/read DDC for EDID, configure video through `hdmi4_configure()`, and configure/start audio when HDMI audio is available. The register layout splits core system registers from the audio/video register block and DDC region, making it clear which routines own each block.

## Dependencies
The header includes `hdmi.h` for shared HDMI types such as `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, `struct omap_dss_audio`, and HDMI/DVI mode enums. It also depends on Linux/DRM types through those shared declarations, including `platform_device` and `seq_file`.

## Integration Points
The HDMI4 top-level driver and HDMI audio path use these declarations to program OMAP4-specific core registers while sharing wrapper, PHY, PLL, and common HDMI abstractions with later HDMI versions. DDC helpers integrate with DRM EDID probing, `hdmi4_configure()` integrates with display bridge enable/mode-set paths, and audio helpers integrate with the OMAP HDMI audio platform device.

## Risks
The register definitions are hardware ABI: wrong offsets or bit meanings can break display bring-up, EDID reads, or audio packets. HDMI4 defines its own `enum hdmi_core_packet_mode`, also present in the HDMI5 header, so include ordering and namespace reuse must be watched. The header exposes several low-level routines that assume the caller has already powered and clocked the core.

## Test/Build Signals
Build coverage comes from compiling the OMAP DRM HDMI4 implementation that includes this header. Useful runtime signals are successful EDID reads, stable HDMI/DVI video output, working audio start/configuration, and meaningful `hdmi4_core_dump()` debugfs output.
