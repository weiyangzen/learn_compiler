# Research: sources/linux/include/uapi/linux/v4l2-controls.h

## Purpose
`v4l2-controls.h` defines the public Video4Linux2 control ID namespace, control classes, enumerated values, and compound payload structures used by classic camera controls, tuner controls, codec controls, stateless codec decode controls, and HDR colorimetry controls. It is split out from `videodev2.h` but is part of the main V4L2 userspace ABI.

## Important APIs/Data Structures
Control classes include `V4L2_CTRL_CLASS_USER`, `CODEC`, `CAMERA`, `FM_TX`, `FLASH`, `JPEG`, `IMAGE_SOURCE`, `IMAGE_PROC`, `DV`, `FM_RX`, `RF_TUNER`, `DETECT`, `CODEC_STATELESS`, and `COLORIMETRY`. User controls start at `V4L2_CID_BASE` and cover brightness, contrast, saturation, hue, audio controls, white balance, gain, flips, power-line frequency, color effects, rotate, background color, illuminators, buffer minimums, alpha, and RGB/CBCR effects. The file reserves private user-control ranges for drivers such as BTTV, S2255, SI476X, TI VPE, ADV7180, TC358743, IMX, CCS, UVC, RKISP1, Mali-C55, and others.

Codec controls use `V4L2_CID_CODEC_BASE` and include stream, audio, MPEG video, H.263, H.264, MPEG4, VP8/VP9, HEVC, and AV1 encode/decode control IDs plus many enum value spaces for profiles, levels, bitrate modes, frame skip modes, refresh modes, and related codec choices. Camera, flash, JPEG, image-source, image-processing, DV, FM receiver, RF tuner, and detection classes each define class-specific ID bases and option enums. Stateless codec controls expose compound structures such as `v4l2_ctrl_h264_sps`, `v4l2_ctrl_h264_pps`, `v4l2_ctrl_h264_slice_params`, `v4l2_ctrl_hevc_sps`, `v4l2_ctrl_hevc_pps`, `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_av1_sequence`, `v4l2_ctrl_av1_frame`, and `v4l2_ctrl_av1_film_grain`. HDR controls include `v4l2_ctrl_hdr10_cll_info` and `v4l2_ctrl_hdr10_mastering_display`.

## Control Flow
The header itself has no executable flow. Runtime control flow is driven by V4L2 control ioctls defined elsewhere: applications query controls, inspect IDs/types/ranges, then set scalar, menu, bitmask, string, array, or compound payload values using these IDs and structures. Stateless codec operation depends on per-frame or per-sequence controls being submitted with media requests so the driver can decode compressed slices/frames.

## Dependencies
It includes `<linux/const.h>` and `<linux/types.h>`. Semantically it depends on the broader V4L2 control core in `videodev2.h`, media request handling for stateless codecs, and driver implementations that bind each control ID to hardware or software behavior.

## Integration Points
The file integrates with V4L2 applications, camera sensor drivers, media controller pipelines, codec drivers, UVC-specific controls, tuner/radio drivers, flash drivers, and stateless video decoder drivers. `uvcvideo.h` consumes the reserved `V4L2_CID_USER_UVC_BASE`, and subdev/video-node APIs expose these controls through the standard V4L2 ioctl surface.

## Risks
The largest risk is ABI stability. Control numeric values are public and must not be renumbered, reused, or normalized across classes. Several aliases and backward-compatibility names remain visible outside `__KERNEL__`, so a translator must preserve them. Compound stateless-codec structures contain many fixed-size arrays, flags, reserved fields, and codec-spec-derived units; incorrect packing, failure to zero reserved fields, or wrong enum interpretation can break decode behavior. The header is very large, so partial parsers that only understand scalar controls can miss essential compound controls.

## Test/Build Signals
Useful signals include UAPI header compilation, V4L2 control enumeration tests with `VIDIOC_QUERYCTRL`/extended controls, driver tests that set representative controls in each class, stateless codec conformance streams for H.264/HEVC/VP8/VP9/MPEG2/AV1, and ABI checks for all `struct v4l2_ctrl_*` sizes and offsets. Build systems should also ensure `videodev2.h` continues to include this header successfully.
