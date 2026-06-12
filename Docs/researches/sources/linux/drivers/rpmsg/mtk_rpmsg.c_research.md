# Research: sources/linux/drivers/rpmsg/mtk_rpmsg.c

## Purpose
Implements MediaTek SCP RPMsg integration by bridging remoteproc subdevice lifecycle, MediaTek IPI callbacks, and RPMsg devices/endpoints.

## Important APIs/Data Structures
`struct mtk_rpmsg_rproc_subdev` stores the platform device, MediaTek rpmsg info callbacks, name-service endpoint, remoteproc subdev, work item, channel list, and mutex. `struct mtk_rpmsg_channel_info` tracks discovered channels. `struct mtk_rpmsg_device` wraps `rpmsg_device`, and `struct mtk_rpmsg_endpoint` wraps `rpmsg_endpoint`.

## Control Flow
`mtk_rpmsg_create_rproc_subdev()` allocates a remoteproc subdevice with prepare, stop, and unprepare callbacks. Prepare creates a name-service endpoint if an NS IPI ID exists. Incoming IPI calls invoke endpoint callbacks. Name-service messages create channel records and schedule work; work registers RPMsg devices. Endpoint creation registers IPI handlers, send/trysend call `send_ipi()`, and destroy unregisters IPI. Stop destroys the NS endpoint, cancels work, unregisters RPMsg devices, and frees channel records.

## Dependencies
Depends on remoteproc subdevices, RPMsg core/internal APIs, MediaTek `mtk_rpmsg_info` callbacks, platform devices, OF child matching, workqueues, mutexes, and IPI transport functions.

## Integration Points
Exported functions `mtk_rpmsg_create_rproc_subdev()` and `mtk_rpmsg_destroy_rproc_subdev()` are used by MediaTek SCP remoteproc code. Child DT nodes can match channels via `mediatek,rpmsg-name`.

## Risks
The `trysend` implementation is currently identical to blocking send behavior per the TODO. Channel registration is asynchronous, so stop must cancel work before clearing channel state. Name-service messages are trusted for channel creation after length and string termination checks.

## Test/Build Signals
Build requires `CONFIG_RPMSG_MTK_SCP`, MediaTek SCP support, and RPMsg internals. Runtime signals are NS endpoint creation, IPI registration, channel device creation, callback delivery, and clean stop/unregister behavior.
