# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-audio.h

## Purpose
`dw-hdmi-audio.h` defines the private platform-data contracts used by the DW-HDMI audio companion drivers. It decouples the audio modules from the parent HDMI core while allowing register access, ELD retrieval, IRQ, and MMIO data to be passed in.

## Important APIs/Data Structures
- Forward declaration `struct dw_hdmi`.
- `struct dw_hdmi_audio_data` contains physical and virtual register base addresses, IRQ, parent HDMI pointer, and `get_eld()` callback for AHB and GP audio users.
- `struct dw_hdmi_i2s_audio_data` contains parent HDMI pointer, parent-provided byte register read/write callbacks, and `get_eld()` callback for the I2S HDMI codec module.

## Control Flow
There is no runtime control flow in this header. The structures are populated by a parent DW-HDMI device and consumed by platform audio drivers at probe and callback time.

## Dependencies
The header depends on kernel physical-address and `__iomem` types being available through including translation units. It intentionally forward declares `struct dw_hdmi` to avoid including the full parent HDMI core definition.

## Integration Points
`dw-hdmi-ahb-audio.c`, `dw-hdmi-gp-audio.c`, and `dw-hdmi-i2s-audio.c` consume these structures as platform data. The ELD callbacks connect ALSA/HDMI codec constraints to the DRM connector state managed by the parent HDMI bridge.

## Risks
The contracts rely on valid platform data from the parent driver; null callbacks or stale parent pointers would fail at runtime. The two structures expose different access models, so using the wrong companion driver for a platform will not provide the expected register interface.

## Test/Build Signals
Build signals are successful compilation of all DW-HDMI audio companion modules that include this header. Runtime validation is indirect through audio driver probe and ELD/register callback behavior.
