# Research: sources/linux/drivers/media/platform/amphion/vpu_drv.c

## Purpose

This file implements the top-level Amphion VPU platform driver. It creates the parent VPU device, maps shared media registers, initializes V4L2/media-device state, registers encoder and decoder video functions, creates the debugfs root, populates child core devices, and coordinates module init/exit with the core driver.

## Important APIs/Data Structures

- Module parameter `debug` enables driver tracing through shared debug macros.
- `vpu_writel()` and `vpu_readl()` access parent VPU register space.
- `vpu_dev_get/put()`, `vpu_enc_get/put()`, and `vpu_dec_get/put()` maintain reference counters and run SoC setup callbacks on first use.
- `vpu_init_media_device()` initializes `struct media_device` and attaches it to `vpu->v4l2_dev`.
- `imx8qxp_res` and `imx8qm_res` provide parent SoC resources and setup/reset callbacks.
- The platform driver `amphion_vpu_driver` binds `nxp,imx8qxp-vpu` and `nxp,imx8qm-vpu`.

## Control Flow

- `vpu_driver_init()` registers the parent platform driver and then registers the core child driver through `vpu_core_driver_init()`.
- `vpu_probe()` allocates `struct vpu_dev`, initializes locks/lists/refcounts/callbacks, maps parent MMIO, loads match data, enables runtime PM, registers the V4L2 device, initializes the media device, sets encoder/decoder function metadata, adds decoder and encoder video functions, registers the media device, creates debugfs root, and populates child devices from the device tree.
- Error paths unwind V4L2/media registrations, video functions, and runtime PM in reverse order.
- `vpu_remove()` removes debugfs, disables PM, unregisters media/V4L2 devices, removes video functions, cleans media state, and destroys the device mutex.
- Module exit unregisters child core driver first and then the parent platform driver.

## Dependencies

- Uses platform device, OF match/populate, runtime PM, V4L2 device, media controller, debugfs, and videobuf2/V4L2 mem2mem infrastructure.
- Calls V4L2 function helpers `vpu_add_func()` and `vpu_remove_func()` from the common V4L2 layer outside this listed subset.
- Uses i.MX8Q setup/reset helpers from `vpu_imx8q.c`.
- Child core lifecycle depends on `vpu_core_driver_init()` and `vpu_core_driver_exit()` from `vpu_core.c`.

## Integration Points

- Parent `struct vpu_dev` is stored as platform driver data and retrieved by child core probes through `dev_get_drvdata(dev->parent)`.
- The debugfs root created here is used by `vpu_dbg.c` for core and instance entries.
- Encoder/decoder `struct vpu_func` entries are registered as user-visible V4L2 video devices and media entities.
- SoC setup callbacks are invoked by `vpu_core.c` when cores acquire/release parent and encoder/decoder references.

## Risks

- Probe ordering matters: child devices are populated after V4L2/media/debugfs parent state is ready, while module exit unregisters core driver before parent driver.
- Reference-count callbacks only call setup on transition to one; mismatched puts can underflow atomics or leave hardware setup active.
- Failure to remove partially added encoder/decoder functions would leak video devices or media entities.
- `debugfs_create_dir()` failure is not fatal; later debugfs helper calls must tolerate a null root.

## Test/Build Signals

- Build signal: module init links parent and core driver registration and exports module metadata.
- Probe signal: compatible parent nodes should create encoder and decoder video devices plus a registered media device.
- Runtime signal: opening encoder/decoder sessions should trigger parent/core setup callbacks through reference counters.
- Cleanup signal: removing the platform device should unregister media/V4L2 devices and remove `/sys/kernel/debug/amphion_vpu` recursively.
