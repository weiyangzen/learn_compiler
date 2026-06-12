# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail.h

## Purpose
Collects Oaktrail/Moorestown display data formats and HDMI-facing declarations. It describes GCT panel timing/descriptor layouts and the private state for the Oaktrail HDMI controller.

## Important APIs/Data Structures
Key packed structures are `oaktrail_timing_info`, `gct_r10_timing_info`, `oaktrail_panel_descriptor_v1`, `oaktrail_panel_descriptor_v2`, `gct_r0`, `gct_r1`, `gct_r10`, and `oaktrail_gct_data`. `struct oaktrail_hdmi_dev` stores HDMI PCI device, MMIO mapping, I2C device, DPMS mode, and saved registers. Prototypes expose Oaktrail HDMI setup, teardown, save/restore, init, CRTC mode set, and DPMS.

## Control Flow
The header contains no executable flow. It provides the memory contracts used when `mid_bios.c` reads firmware GCT data and when HDMI code stores per-controller state.

## Dependencies
Requires DRM display-mode types and PCI/MMIO types through including files. It forward-declares `psb_intel_mode_device`.

## Integration Points
Included by `psb_drv.h`, making Oaktrail structures visible throughout GMA500. `mid_bios.c` fills `oaktrail_gct_data`; `oaktrail_lvds.c` converts timing fields into a fixed panel mode; HDMI files use `oaktrail_hdmi_dev`.

## Risks
Packed bitfield layouts are compiler- and endian-sensitive. Firmware data is trusted by downstream code, so incorrect GCT sizes or indexes can poison panel timings.

## Test/Build Signals
Compile success validates type visibility across Oaktrail files. Runtime signal is successful GCT panel mode generation and HDMI save/restore using the declared state.
