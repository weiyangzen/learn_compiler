# Research: sources/linux/include/drm/display/drm_dp.h

## Purpose
This header is the central DisplayPort protocol constant and packet-layout definition file for DRM. It maps DPCD addresses, AUX request/reply values, MSA bits, DSC/PSR/FEC/LTTPR/MST/HDCP/PCON/tunneling registers, sideband message constants, and secondary data packet structures into C macros and enums.

## Important APIs/data structures
- AUX constants define request opcodes, reply masks, and `DP_AUX_MAX_PAYLOAD_BYTES`.
- DPCD macros define receiver capability fields, downstream port capabilities, eDP features, DSC capability block offsets, FEC, link training, lane status, sink count/IRQ vectors, branch/device identity, PCON registers, HDCP offsets, DP tunneling registers, and LTTPR register address helpers.
- `enum drm_dp_phy` names the DPRX and LTTPR PHY instances; macros such as `DP_PHY_LTTPR()`, `DP_LTTPR_REG()`, and `DP_FEC_REG()` derive per-repeater addresses.
- MST constants define peer device types, sideband request/reply IDs, NAK reasons, I2C transaction mode bits, and physical/logical port numbers.
- `struct dp_sdp_header` and `struct dp_sdp` model DP secondary data packets.
- `enum dp_pixelformat`, `enum dp_colorimetry`, `enum dp_dynamic_range`, `enum dp_content_type`, and `enum operation_mode` describe VSC and Adaptive-Sync SDP payload semantics.

## Control flow
This header contains no executable control flow beyond address/value macros. It is consumed by helper implementations and drivers that perform AUX transactions, parse DPCD capability blocks, run link training, configure DSC/FEC/PSR/PCON, handle MST sideband messages, and pack SDP payloads.

## Dependencies
It includes `<linux/types.h>` for fixed-width integer types. Several macros rely on `BIT()` availability through consumer include contexts. It is included by higher-level DRM DP helper headers and indirectly by DSC helpers that embed `dp_sdp_header`.

## Integration points
Every DRM DisplayPort implementation uses this file as the shared protocol vocabulary. It integrates with AUX helper transfer code, MST topology helpers, eDP panel/backlight logic, HDCP helpers, PCON HDMI conversion support, DP tunneling, DSC PPS transport, and infoframe/SDP packing.

## Risks
This file encodes many hardware-visible values; mistakes propagate broadly across drivers. Some registers share addresses under different spec interpretations, so context matters. Macros that compute repeater/FEC addresses must only be used with valid PHY enum values. Packed SDP layout must remain ABI-compatible with the DP specification.

## Test/build signals
Build signals include broad DRM DP driver compilation and no macro/name conflicts. Runtime signals are successful DPCD probing, link training, MST sideband operation, DSC/FEC/PSR feature negotiation, PCON conversion, HDCP register access, and valid SDP packet transmission.
