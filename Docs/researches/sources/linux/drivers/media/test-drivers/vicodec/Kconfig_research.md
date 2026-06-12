# Research: sources/linux/drivers/media/test-drivers/vicodec/Kconfig

## Purpose

This Kconfig file defines the `VIDEO_VICODEC` symbol for the virtual codec test driver. The driver emulates V4L2 memory-to-memory codec devices and is intended for exercising codec APIs without hardware.

## Important APIs/Data Structures

- `config VIDEO_VICODEC` is a tristate symbol named "Virtual Codec Driver".
- It depends on `VIDEO_DEV`.
- It selects `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, and `MEDIA_CONTROLLER`.
- Help text positions it as comparable to `vim2m` but focused on emulated hardware codec behavior.

## Control Flow

- The symbol is visible only inside the parent `V4L_TEST_DRIVERS` menu.
- When enabled, the sibling Makefile builds `vicodec.o` from `vicodec-core.o`, `codec-fwht.o`, and `codec-v4l2-fwht.o`.
- As a tristate, it can be built into the kernel or as a module.

## Dependencies

- Requires V4L2 video device core support.
- Selects videobuf2 vmalloc memory handling, the V4L2 mem2mem framework, and media controller support used by `vicodec-core.c`.

## Integration Points

- `drivers/media/test-drivers/Kconfig` sources this file.
- `drivers/media/test-drivers/vicodec/Makefile` consumes `CONFIG_VIDEO_VICODEC`.
- Userspace integration is through the video devices registered by `vicodec-core.c`.

## Risks

- Selected dependencies must track implementation requirements; removing media-controller use or vb2 backend support from code would require Kconfig cleanup.
- Enabling this test driver introduces virtual video nodes, which can affect userspace test environments that enumerate all V4L2 devices.

## Test/Build Signals

- `CONFIG_VIDEO_VICODEC=m` should compile a loadable `vicodec` module.
- Loading the module should register virtual stateful encoder, stateful decoder, and stateless decoder video devices as implemented in `vicodec-core.c`.
