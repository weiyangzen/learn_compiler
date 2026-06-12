# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.c

## Purpose
- Packs raw HDMI infoframe bytes into the register-oriented `packed_hdmi_infoframe` layout used by nouveau SOR HDMI helpers.

## Important APIs/Data Structures
- Exports `pack_hdmi_infoframe(struct packed_hdmi_infoframe *packed_frame, u8 *raw_frame, ssize_t len)`.
- Populates `header`, `subpack0_low`, `subpack0_high`, `subpack1_low`, and `subpack1_high`.
- Handles raw frames up to 17 bytes and truncates longer inputs to the supported hardware packing size.

## Control Flow
- Uses a fallthrough `switch` from `len` down to zero, progressively OR-ing bytes into little register fields.
- For `len > 17`, the `default` case intentionally falls into the 17-byte case, truncating extra payload.
- Zero-length frames leave all packed fields zeroed.

## Dependencies
- Depends on `hdmi.h` for the packed structure and kernel `fallthrough` annotation support.
- Called by generation HDMI helpers in files such as `gk104.c` and `gv100.c`.

## Integration Points
- HDMI AVI/VSI infoframe programming callbacks pack DRM-provided raw frame data with this helper before writing SOR packet registers.
- Provides a shared packing convention across generations with different register addresses but similar packet field shapes.

## Risks
- Assumes no valid hardware-programmed infoframe needs more than 17 bytes; larger frames are silently truncated.
- Byte ordering must match the hardware packet register layout; changes affect all callers.
- The helper does no NULL or length validation beyond switch behavior, so callers must pass valid buffers for nonzero sizes.

## Test/Build Signals
- Build verifies callers share the same structure definition.
- Runtime validation comes from correct HDMI AVI/VSI infoframes on sinks, especially colorimetry, aspect, and vendor-specific metadata behavior.
