# Research: sources/linux/drivers/dma/idxd/cdev.c

## Purpose
This file implements the IDXD userspace character-device interface for user work queues. It manages char-device registration, per-open user contexts with PASID/SVA binding, portal mmap and descriptor submission, event-log-assisted completion-record fault cleanup, and the `user` subdriver that enables user work queues.

## Important APIs/data structures
- Global cdev allocation context: `struct idxd_cdev_context ictx[IDXD_TYPE_MAX]`, global `file_ida`.
- Runtime objects:
  - `struct idxd_cdev`: per-workqueue character device wrapper.
  - `struct idxd_user_context`: per-open file context holding WQ, task/mm, PASID/SVA, counters, and a synthetic `idxd_dev`.
- File operations: `idxd_cdev_open`, `idxd_cdev_release`, `idxd_cdev_mmap`, `idxd_cdev_write`, `idxd_cdev_poll`.
- Device-management helpers: `idxd_wq_add_cdev`, `idxd_wq_del_cdev`, `idxd_cdev_register`, `idxd_cdev_remove`.
- PASID/event helpers: `idxd_xa_pasid_remove`, `idxd_cdev_evl_drain_pasid`, `idxd_user_counter_increment`, `idxd_copy_cr`.
- User subdriver hooks: `idxd_user_drv_probe`, `idxd_user_drv_remove`, exported `idxd_user_drv`.

## Control flow
- Global setup starts in `idxd_cdev_register()`, which allocates a char-device major and initializes a minor `ida` for both DSA and IAX namespaces. `idxd_cdev_remove()` unregisters them.
- When a work queue is bound to the `user` subdriver, `idxd_user_drv_probe()` checks that the parent device is enabled and SVA/user PASID support is available, creates a per-WQ workqueue, marks the WQ as `IDXD_WQT_USER`, enables it through `idxd_drv_enable_wq()`, and creates a char device with `idxd_wq_add_cdev()`.
- `idxd_cdev_open()` enforces exclusivity for dedicated WQs, allocates a `idxd_user_context`, optionally binds the calling `mm` with `iommu_sva_bind_device()`, inserts the PASID into `wq->upasid_xa`, programs dedicated-WQ PASID if needed, creates a synthetic child device named `fileN`, and increments the WQ refcount.
- `mmap` path maps the limited work-queue portal page from the WQ BAR into userspace, forbidding unsafe direct user submission unless the device is marked `user_submission_safe` or the caller has `CAP_SYS_RAWIO`.
- `write` path iterates fixed-size user descriptors, copies them from userspace, validates batch restrictions and completion-address alignment, and submits them either by `iosubmit_cmds512()` for dedicated WQs or `idxd_enqcmds()` with caller PASID for shared WQs.
- `poll` exposes software error state via `wq->err_queue`.
- Release path unregisters the synthetic `fileN` device. Actual cleanup occurs in `idxd_file_dev_release()`: drain outstanding work, disable/reset PASID state if required, drain event-log entries for that PASID, unbind SVA, remove PASID from the xarray, free the context, and decrement the WQ refcount.
- `idxd_user_drv_remove()` tears down the cdev, disables the WQ, destroys the per-WQ workqueue, and resets the WQ type.

## Dependencies
- Linux cdev, fs, poll, IOMMU SVA, xarray, and MM helpers.
- IDXD register definitions and common driver APIs from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).
- WQ enable/disable and PASID programming from [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c).
- Descriptor submission helpers provided elsewhere through `idxd_enqcmds()` and portal helpers declared in [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Integration points
- Char devices are attached beneath WQ config devices on the custom `dsa` bus.
- The `user` subdriver complements the `idxd` device driver and `dmaengine` kernel-WQ driver; binding decisions can also be steered by the compatibility shim in [compat.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/compat.c).
- `idxd_copy_cr()` is a cross-file service for completion-record page-fault handling work, likely consumed by the omitted IRQ/fault path.

## Risks
- Userspace direct submission is security-sensitive; this file explicitly blocks unsafe batch submission on older DSA devices and requires strict completion-record alignment.
- Dedicated WQs allow only one opener at a time; incorrect refcount handling could deadlock re-open or leak active resources.
- PASID and synthetic file-device lifecycle are intertwined; error unwinding paths are complex and depend on xarray/SVA cleanup ordering.
- `idxd_cdev_poll()` reports only global software error state, not per-descriptor readiness.

## Test/build signals
- Successful `idxd_cdev_register()` is required during module init before PCI probing.
- Runtime signals include successful creation of `/dev/dsa/...` or `/dev/iax/...` cdev nodes, successful `fileN` child device creation on open, working portal mmap, and clean unbind through `idxd_user_drv_remove()`.
