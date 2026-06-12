# Research: sources/linux/drivers/media/dvb-core/dvbdev.c

## Purpose

This file is the DVB core device-registration layer. It owns the DVB major char device, adapter list, minor mapping, generic open/release/ioctl helpers, per-device registration/unregistration, optional media-controller entity/link creation, adapter numbering, DVB ioctl usercopy support, optional I2C module probing helpers, and class/device-node creation.

## Important APIs/data structures

- Global state includes `dvb_adapter_list`, `dvb_minors[]`, `minor_rwsem`, `dvbdev_register_lock`, `dvbdev_mutex`, and the reusable `dvbdevfops_list`.
- Device name/type mapping is in `dnames[]`; static-minor builds use `minor_type[]` and `nums2minor()`, while dynamic-minor builds scan `dvb_minors`.
- Generic exported helpers are `dvb_generic_open()`, `dvb_generic_release()`, `dvb_generic_ioctl()`, `dvb_usercopy()`, `dvb_register_device()`, `dvb_remove_device()`, `dvb_unregister_device()`, `dvb_device_get()`, and `dvb_device_put()`.
- Adapter APIs are `dvb_register_adapter()` and `dvb_unregister_adapter()`.
- Optional I2C helpers are `dvb_module_probe()` and `dvb_module_release()`.
- Module init/exit are `init_dvbdev()` and `exit_dvbdev()`.

## Control flow

Module initialization reserves the DVB major/minor range, installs a single cdev whose open method is `dvb_device_open()`, and creates the `dvb` class with uevent and devnode callbacks. Opening any DVB minor looks up `dvb_minors[minor]`, gets and replaces the file operations with the real device fops, stores a referenced `dvb_device` in `file->private_data`, and calls the device-specific open.

`dvb_register_adapter()` chooses an adapter number from caller preference or the first free slot, initializes adapter fields and locks, and links the adapter globally. `dvb_register_device()` finds a free device id on the adapter, allocates a `dvb_device`, reuses or copies fops for this module/type/template, initializes refcount and wait queue, reserves a minor under `minor_rwsem`, registers optional media-controller nodes, creates the class device, and links the device to the adapter. Removal clears the minor table, drops the minor reference, frees media-controller resources, destroys the class device, and unlinks from the adapter.

`dvb_generic_open()` and `dvb_generic_release()` implement the reader/writer/users counters shared by many DVB devices. `dvb_usercopy()` copies ioctl payloads into stack or heap kernel buffers based on `_IOC_SIZE()`, invokes the provided kernel ioctl handler, normalizes `-ENOIOCTLCMD` to `-ENOTTY`, and copies read results back to userspace.

## Dependencies

This file depends on Linux cdev/class/device APIs, fs/file operations, mutexes/rwsems/krefs, I2C support when enabled, media-controller APIs when enabled, and DVB public headers. Media graph code depends on tuner pad definitions and media entity/interface/link helpers.

## Integration points

Every DVB core subdevice in this work item registers through `dvb_register_device()`: frontends, CA, net, and other demux/DVR components outside this set. Frontend and CA open/release paths use `dvb_generic_open()`/`release()`, and ioctl wrappers use `dvb_usercopy()`. Media-controller graph creation links frontend, tuner, demux, CA, DVR, connector, and interface nodes when `CONFIG_MEDIA_CONTROLLER_DVB` is active. Adapter drivers call adapter registration before registering subdevices and unregister after teardown.

## Risks

Minor-table lifetime and refcounting are critical: `dvb_device_open()` takes a reference while replacing fops, `dvb_remove_device()` drops the minor reference, and final free happens via kref. Error paths in `dvb_register_device()` must undo fops-node allocation, list insertion, minor reservation, media resources, and class device creation in the right order. Generic reader/writer counters are not internally locked by `dvb_generic_open()`, so callers rely on higher-level open serialization. `dvb_usercopy()` trusts ioctl direction/size metadata; driver ioctls with embedded userspace pointers must handle those explicitly.

## Test/build signals

Build signals include successful DVB core module compilation across dynamic/static minor and media-controller configurations. Runtime signals include class creation, `/dev/dvb/adapterN/typeM` devnodes, correct uevents (`DVB_ADAPTER_NUM`, `DVB_DEVICE_TYPE`, `DVB_DEVICE_NUM`), successful adapter/device register and unregister, correct `-EBUSY` behavior for exhausted users/readers/writers, and no stale minors after removal. Media-controller tests should verify entity/interface/link creation and cleanup. I2C helper tests should verify module request, client binding, module refcount acquisition, release, and failure cleanup.
