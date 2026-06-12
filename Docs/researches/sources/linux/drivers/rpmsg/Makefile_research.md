# Research: sources/linux/drivers/rpmsg/Makefile

## Purpose
Maps RPMsg Kconfig symbols to bus core, user interfaces, name service, and transport objects.

## Important APIs/Data Structures
Defines object lists for `rpmsg_core`, `rpmsg_char`, `rpmsg_ctrl`, `rpmsg_ns`, MediaTek SCP, Qualcomm GLINK/SMD, and virtio transports. `qcom_glink-objs` combines `qcom_glink_native.o` and `qcom_glink_ssr.o`.

## Control Flow
Kbuild compiles objects according to `CONFIG_RPMSG_*` symbols. It also adds `-I$(src)` for `qcom_glink_native.o`, allowing local trace/header includes.

## Dependencies
Depends on symbols from `drivers/rpmsg/Kconfig`. The GLINK aggregate object depends on both native protocol and SSR support files.

## Integration Points
Integrates all RPMsg transports into the Linux drivers/rpmsg build.

## Risks
The GLINK object composition means native and SSR pieces are linked as one module/object for `CONFIG_RPMSG_QCOM_GLINK`.

## Test/Build Signals
Build validation is enabling representative RPMsg transports and confirming the expected object files are compiled and linked.
