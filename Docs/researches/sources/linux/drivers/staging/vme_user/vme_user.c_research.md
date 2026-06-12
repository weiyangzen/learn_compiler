# Research: sources/linux/drivers/staging/vme_user/vme_user.c

## Purpose
`vme_user.c` is a userspace access driver for the VME framework. It exposes a fixed major/minor character-device layout with four master windows, four slave windows, and one control device, preserving an older `/dev/bus/vme/*` style interface while using the generic VME API underneath.

## Important APIs/data structures
`struct image_desc` stores per-minor kernel buffer, DMA/PCI buffer address, buffer size, mutex, sysfs device, VME resource, and mmap count. `struct vme_user_vma_priv` tracks mapped master-window references. File operations are `read`, `write`, `llseek`, `unlocked_ioctl`, compat ioctl, and `mmap_prepare`. Ioctls from `vme_user.h` get/set master and slave windows or generate a VME interrupt. The module parameter `bus[]` selects the single bridge/slot instance to bind.

## Control flow
Module init refuses to register without a `bus` parameter, then registers a `vme_driver` for up to `VME_MAX_SLOTS`. Match compares VME bus number and slot number. Probe creates the char-device region and cdev, requests four slave resources with A24/SCT and coherent buffers, requests four master resources with A32/SCT/D32 and bounce buffers, registers a class, and creates device nodes. Reads/writes dispatch by minor type: master I/O calls `vme_master_read/write()` through a kernel buffer; slave I/O copies to/from the backing buffer. Master mmap delegates to `vme_master_mmap_prepare()` and tracks active mappings to prevent window reconfiguration while mapped. Remove unwinds devices, buffers, resources, cdev, and device numbers.

## Dependencies
The file depends on Linux char-device, sysfs class/device, uaccess, mmap, DMA, mutex, and the VME API headers. It does not include `vme_bridge.h`, keeping bridge details private.

## Integration points
It is a VME client of `vme.c` and can run on real or fake bridges. Its userspace ABI is the fixed major 221 minor layout plus ioctl structures from `vme_user.h`.

## Risks
The interface intentionally exposes low-level aspace/cycle/width values to userspace despite comments warning this is undesirable. Only one user bridge is supported. There are edge cases when image size is zero because read/write checks use `image_size - 1`. Probe error unwinding assumes resource pointers are valid for partially initialized ranges. Slave removal disables with `VME_A32` regardless of prior configuration.

## Test/build signals
Runtime signals are module init with a valid `bus` parameter, successful probe and creation of `/dev/bus/vme/m0..m3`, `/dev/bus/vme/s0..s3`, and `/dev/bus/vme/ctl`, successful ioctl get/set operations, successful master reads/writes or mmap, and clean remove without resource warnings.
