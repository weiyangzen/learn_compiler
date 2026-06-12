# Research: sources/linux/include/linux/rpmsg/mtk_rpmsg.h

## Purpose
This header exposes the MediaTek rpmsg glue used to connect platform IPI operations to a remoteproc subdevice.

## Important APIs/Data Structures
`ipi_handler_t` defines the IPI receive callback signature. `struct mtk_rpmsg_info` contains transport callbacks for registering an IPI handler, unregistering it, sending an IPI, and identifying the name-service IPI id. Public helpers are `mtk_rpmsg_create_rproc_subdev()` and `mtk_rpmsg_destroy_rproc_subdev()`.

## Control Flow
A platform driver supplies `mtk_rpmsg_info`, creates an `rproc_subdev`, and the subdevice uses the supplied IPI callbacks to register handlers and exchange rpmsg/name-service traffic. Destroy tears down the subdevice and unregisters its integration.

## Dependencies
The header depends on `linux/platform_device.h` and `linux/remoteproc.h`. It assumes the implementation manages the remoteproc lifecycle and platform-device-specific IPI backend.

## Integration Points
This is a bridge between MediaTek platform IPI/mailbox style communication and the generic remoteproc/rpmsg stack. The `ns_ipi_id` field integrates dynamic rpmsg service discovery when supported.

## Risks
The callback contract must match backend expectations for timeout units, handler lifetime, and private data. An unsupported name-service id is represented by `-1`; callers must not treat that as a valid unsigned IPI id.

## Test/Build Signals
Build signals come from MediaTek remoteproc/rpmsg configurations. Runtime signals include subdevice probe/remove, IPI registration failures, name-service traffic, send timeout handling, and clean unregister during remoteproc shutdown.
