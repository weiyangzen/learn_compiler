# Research: sources/linux/drivers/rpmsg/rpmsg_char.h

## Purpose
This header declares the internal interface between rpmsg control devices and rpmsg endpoint character devices. It lets transports or control devices create and destroy `/dev/rpmsgN` endpoint nodes when `CONFIG_RPMSG_CHAR` is enabled.

## Important APIs and data structures
The declared APIs are `rpmsg_chrdev_eptdev_create(struct rpmsg_device *rpdev, struct device *parent, struct rpmsg_channel_info chinfo)` and `rpmsg_chrdev_eptdev_destroy(struct device *dev, void *data)`. No new data structures are defined here; it relies on `struct rpmsg_device`, `struct device`, and `struct rpmsg_channel_info` from kernel headers.

## Control flow
When rpmsg char support is enabled, callers link to the real functions implemented in `rpmsg_char.c`. When disabled, static inline stubs return `-ENXIO`, allowing callers such as `rpmsg_ctrl.c` and `qcom_smd.c` to compile while cleanly reporting unavailable character endpoint support.

## Dependencies
The header depends on the rpmsg public type definitions being visible to includers. Conditional compilation is driven by `IS_ENABLED(CONFIG_RPMSG_CHAR)`.

## Integration points
The main integration point is `rpmsg_ctrl.c`, which calls `rpmsg_chrdev_eptdev_create()` after `RPMSG_CREATE_EPT_IOCTL`. Qualcomm SMD also calls into the control-device path to expose a per-edge control interface.

## Risks
Because disabled stubs return `-ENXIO`, callers need to surface that failure meaningfully to userspace or probe logs. The destroy helper is intended for endpoint devices created by the char layer; passing unrelated child devices would be a misuse of the API.

## Test and build signals
A build with `CONFIG_RPMSG_CHAR=y` or `m` should resolve the real symbols from `rpmsg_char.c`. A build without rpmsg char support should still compile callers and fail endpoint creation paths with `-ENXIO`.
