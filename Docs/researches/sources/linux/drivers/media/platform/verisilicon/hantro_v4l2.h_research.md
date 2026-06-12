# Research: sources/linux/drivers/media/platform/verisilicon/hantro_v4l2.h

## Purpose
This header exposes the Hantro driver's V4L2-facing operation tables and format-reset helpers to the rest of the driver. It is the small contract between the generic Hantro device setup code and the V4L2 implementation in `hantro_v4l2.c`.

## Important APIs/Data Structures
- `HANTRO_FORCE_POSTPROC` and `HANTRO_AUTO_POSTPROC`: boolean constants used to request or avoid postprocessing while selecting raw formats.
- `extern const struct v4l2_ioctl_ops hantro_ioctl_ops`: ioctl dispatch table implemented in `hantro_v4l2.c`.
- `extern const struct vb2_ops hantro_queue_ops`: videobuf2 queue callback table implemented in `hantro_v4l2.c`.
- `hantro_reset_raw_fmt()`: resets the raw queue format for a bit depth and postprocessing policy.
- `hantro_reset_fmts()`: resets encoded and raw formats to defaults.
- `hantro_get_format_depth()`: maps V4L2 fourccs to 8-bit or 10-bit depth.
- `hantro_get_default_fmt()`: selects the default `struct hantro_fmt` for coded/raw direction, depth, and postprocessing.

## Control Flow
There is no runtime control flow in this header. Compilation units include it to gain access to the exported V4L2 operations and helper prototypes. The `HANTRO_FORCE_POSTPROC` and `HANTRO_AUTO_POSTPROC` constants feed callers that need deterministic postprocessing selection.

## Dependencies
- Includes `hantro.h`, which supplies `struct hantro_ctx` and `struct hantro_fmt`.
- Depends on V4L2/vb2 type definitions being available through the included Hantro headers or their include chain.

## Integration Points
- Device registration code uses `hantro_ioctl_ops` and `hantro_queue_ops` to bind V4L2 and vb2 callbacks to video devices.
- Codec or context initialization paths can call the format helpers without depending on internal static functions from `hantro_v4l2.c`.
- Postprocessor users share the same boolean policy constants, reducing ambiguity around forced versus automatic postprocessing.

## Risks
- Because this header exposes shared driver contracts, prototype drift from `hantro_v4l2.c` would break builds.
- The boolean postprocessing constants are intentionally simple; callers must still pass the correct policy for their queue direction and hardware path.
- Any expansion of bit-depth handling must keep `hantro_get_format_depth()` semantics aligned with format tables.

## Test/Build Signals
- Build failures will catch missing `struct hantro_ctx` or `struct hantro_fmt` visibility and mismatched function signatures.
- Runtime validation is indirect: format reset and enum behavior exercised through V4L2 ioctls depends on these exported helpers being wired correctly.
