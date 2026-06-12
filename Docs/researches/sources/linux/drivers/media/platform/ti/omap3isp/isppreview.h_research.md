# Research: sources/linux/drivers/media/platform/ti/omap3isp/isppreview.h

## Purpose

`isppreview.h` declares the OMAP3 ISP preview engine state, public lifecycle/ISR APIs, pad and link constants, feature bits, controls limits, Y/C byte-order modes, and the internal parameter container used by `isppreview.c`.

## Important APIs/Data Structures

- Brightness and contrast constants define V4L2 control ranges/defaults.
- `OMAP3ISP_PREV_CONTRAST`, `OMAP3ISP_PREV_BRIGHTNESS`, and `OMAP3ISP_PREV_FEATURES_END` extend UAPI preview feature bits.
- `enum preview_input_entity` records whether preview reads from CCDC, memory, or no source.
- `PREVIEW_OUTPUT_RESIZER` and `PREVIEW_OUTPUT_MEMORY` are output link flags.
- `enum preview_ycpos_mode` describes packed YUV byte ordering.
- `struct prev_params` contains all configurable preview processing parameters plus busy/update/feature masks.
- `struct isp_prev_device` is the persistent module object: V4L2 subdevice, pads, formats, crop, controls, links, input/output video nodes, double-buffered parameter state, stream state, waitqueue, and stop flag.
- Public functions cover init/cleanup, media entity registration, ISR handling, busy polling, and context restore.

## Control Flow

The header's structures support a staged configuration flow. Userspace control/ioctl paths update inactive `prev_params`; stream setup and ISR paths lock, switch, and apply active parameters; media links select memory or CCDC input and resizer or memory output; format/crop operations update `formats` and `crop`; streaming uses `state`, `wait`, and `stopping` for synchronized transitions.

## Dependencies

The header includes `<linux/omap3isp.h>` for UAPI preview config structs and feature bits, `<linux/types.h>`, `<media/v4l2-ctrls.h>`, and `ispvideo.h`. It forward-declares `struct isp_device` for lifecycle APIs.

## Integration Points

`struct isp_prev_device` is embedded in the top-level ISP device. `video_in` and `video_out` connect to `ispvideo`; `ctrls` connects to V4L2 control handling; `subdev` and `pads` connect to media-controller graph setup; ISR functions are dispatched from the ISP interrupt path; context restore is used after hardware context loss.

## Risks

`prev_params` stores many UAPI structs by value, so UAPI layout changes ripple into this private state and the offset table in `isppreview.c`. The `params.active` bitmask selects which of two parameter banks is active per feature, making correct lock discipline mandatory. Output flags are bitmasks, while input is an enum; link setup must preserve the intended exclusivity constraints. Feature-bit additions must keep `OMAP3ISP_PREV_FEATURES_END` and `update_attrs[]` in sync.

## Test/Build Signals

Compile signals include successful inclusion by `isppreview.c` and any ISP core code using the public prototypes. Runtime signals include initialized controls, correct two-pad media entity, valid input/output video nodes, ISR dispatch to the declared handlers, and successful context restore after suspend/resume or ISP reset.
