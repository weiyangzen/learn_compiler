# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_lif.c

## Purpose
This file implements the VSP1 LIF LCD Controller Interface entity. LIF is the display-output bridge used in DU-driven pipelines, converting WPF output into the LCD/DU interface with SoC-specific threshold programming.

## Important APIs/data structures
- `struct vsp1_lif` embeds the common entity.
- `lif_codes[]` supports ARGB8888 and AYUV media-bus formats.
- `lif_configure_stream()` computes and writes LIF buffer thresholds, output threshold, control enable bits, and optional LBA values.
- `vsp1_lif_create()` creates an indexed two-pad internal entity.

## Control flow
The top-level driver creates LIFs only for non-UAPI display mode. DRM pipeline setup configures formats from WPF source to LIF sink. During stream configuration, LIF reads the source pad format, selects thresholds based on hardware version, writes `VI6_LIF_CSBTH` and `VI6_LIF_CTRL`, and writes non-default LBA values when required by feature flags.

## Dependencies
It depends on VSP1 core, display-list, LIF header, generic entity pad helpers, V4L2 subdev/media-bus APIs, and LIF register/version macros.

## Integration points
`vsp1_drm.c` connects WPF output to LIF and starts DU display pipelines. `vsp1_drv.c` creates one LIF per hardware LIF count when the userspace API is disabled.

## Risks
Threshold values are SoC-version-specific and partly undocumented. The control register uses `format->code == 0` to set `CFMT`, which relies on upstream format conventions. Non-zero LBA programming is required for specific hardware to avoid artifacts and must remain tied to the correct feature flag.

## Test/build signals
Build signals include LIF register macros and version constants resolving. Runtime signals include successful DU pipeline enable, no display artifacts on NON_ZERO_LBA devices, correct output size propagation, and LIF enable register writes in committed display lists.
