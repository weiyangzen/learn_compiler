# Research: sources/linux/include/linux/imx-media.h

## Purpose
Defines i.MX media-driver private V4L2 event and control identifiers.

## Important APIs/Data Structures
`V4L2_EVENT_IMX_CLASS`, `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR`, and `enum imx_ctrl_id` identify frame-interval-monitor controls such as enable, count, tolerances, skipped frames, input-capture edge, and channel.

Enums: `enum imx_ctrl_id`.
Representative macros/constants: `__LINUX_IMX_MEDIA_H__`, `V4L2_EVENT_IMX_CLASS`, `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR`.

## Control Flow
i.MX media subdevices emit private events and expose controls using these IDs; user or bridge code handles them through V4L2 control/event APIs.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Depends on V4L2 private event/control base constants supplied by media headers included by users of this file.

## Risks
Private IDs must remain consistent across driver and userspace expectations. Collisions with other private control ranges would break control dispatch.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
