# Research: sources/linux/include/drm/display/drm_dsc.h

## Purpose
This header defines VESA Display Stream Compression 1.1/1.2 configuration and Picture Parameter Set layouts for DRM. It provides constants, source-side configuration structures, the packed 128-byte PPS payload, and a DP PPS infoframe container.

## Important APIs/data structures
- Constants define DSC buffer range counts, mux word sizes, pixels per group, rate-control model constants, PPS bit shifts, masks, and native 4:2:0/4:2:2 flags.
- `struct drm_dsc_rc_range_parameters` contains min QP, max QP, and bits/group offset for one rate-control range.
- `struct drm_dsc_config` is the source-side configuration model with line buffer depth, bits per component, RGB conversion, slice geometry, picture geometry, rate-control parameters, delays, offsets, VBR/block prediction/native modes, mux/chunk sizes, DSC version, and second-line/native-420 fields.
- `struct drm_dsc_picture_parameter_set` is the packed 128-byte PPS layout with big-endian multi-byte fields matching the DSC specification.
- `struct drm_dsc_pps_infoframe` combines a `dp_sdp_header` and PPS payload for DP transport.

## Control flow
This header contains data definitions only. Drivers and helpers populate `drm_dsc_config`, compute or fill rate-control fields, pack it into `drm_dsc_picture_parameter_set`, and transmit it through a DP secondary data packet or equivalent hardware registers before enabling DSC.

## Dependencies
It includes `<drm/display/drm_dp.h>` because `drm_dsc_pps_infoframe` embeds `struct dp_sdp_header`. It uses Linux fixed-width and endian types, boolean fields, and packed layout attributes.

## Integration points
DSC encoder configuration, DP helper PPS transport, PCON DSC override paths, and DRM drivers with DSC-capable display pipelines consume these structures. The PPS infoframe is the direct bridge to DP SDP transport.

## Risks
The packed PPS layout is hardware/spec visible; field order, endian encoding, and reserved bytes must remain exact. Many `drm_dsc_config` values are interdependent, so partial initialization can create invalid PPS data. Native 4:2:0/4:2:2 and DSC version fields change interpretation of later fields.

## Test/build signals
Build signals include DSC helpers and DP drivers compiling against the structures. Runtime signals include valid PPS packet contents, sink acceptance of DSC modes, correct slice/chunk sizing, no underrun/compression artifacts, and compatibility with DSC 1.1 pre-SCR and DSC 1.2 modes.
