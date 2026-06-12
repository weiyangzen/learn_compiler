# Research: sources/linux/drivers/staging/media/imx/imx-ic-common.c

## Purpose
`imx-ic-common.c` is the registration dispatcher for i.MX IPU Image Converter subdevices. It maps media group IDs to specific IC task implementations, initializes common `imx_ic_priv` state, registers V4L2 subdevices, and unregisters them.

## Important APIs/data structures
- `imx_media_ic_register()` creates and registers an IC subdevice for PRP, PRPENC, or PRPVF group IDs.
- `imx_media_ic_unregister()` removes the task implementation, unregisters the subdev, and cleans the media entity.
- `ic_ops[]` maps `IC_TASK_PRP` to `imx_ic_prp_ops` and encoder/viewfinder tasks to `imx_ic_prpencvf_ops`.
- `struct imx_ic_priv` from `imx-ic.h` stores common IPU device, IPU handle, subdev, task ID, and task-private pointer.

## Control flow
Registration allocates `imx_ic_priv` with device-managed memory, identifies the task from `grp_id`, initializes the V4L2 subdev using the task’s operation tables, sets entity metadata and name, calls the task-specific `init()`, then registers the subdev with the V4L2 device. If registration fails, the task-specific `remove()` runs. Unregistration calls the task-specific remove path first, then unregisters and cleans up the media entity.

## Dependencies
The file depends on V4L2 device/subdev APIs, local i.MX media group IDs and naming helpers from `imx-media.h`, IPU device helpers, and task operation exports from `imx-ic-prp.c` and `imx-ic-prpencvf.c`.

## Integration points
The broader i.MX media device code calls `imx_media_ic_register()` while building internal subdevices. The returned V4L2 subdev participates in media graph links and delegates behavior to the selected IC task implementation.

## Risks
Unknown group IDs return `-EINVAL`, so callers must pass exact i.MX media group constants. The task implementation must initialize pads and task-private state before registration. Unregister assumes a valid subdev created by this file.

## Test/build signals
Build confirms all `imx_ic_*_ops` symbols resolve. Runtime signals include successful subdev names for PRP/PRPENC/PRPVF, media entity pads present, and clean register/unregister without leaks or dangling links.
