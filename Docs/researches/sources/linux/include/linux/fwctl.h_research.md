# Research: sources/linux/include/linux/fwctl.h

## Purpose
This header defines the fwctl kernel driver interface for exposing controlled firmware command channels through a character device. It lets drivers register firmware RPC and info operations while the core manages device lifetime and per-file contexts.

## Important APIs/Data Structures
`struct fwctl_ops` contains the UABI `device_type`, per-FD context size, optional open/close hooks, `info()`, and `fw_rpc()`. `struct fwctl_device` embeds `struct device`, `struct cdev`, a user-context list, registration `rw_semaphore`, and driver ops pointer. `struct fwctl_uctx` represents per-open user context. APIs include `_fwctl_alloc_device()`, `fwctl_alloc_device()`, `fwctl_get()`, `fwctl_put()`, `fwctl_register()`, and `fwctl_unregister()`.

## Control Flow
A driver allocates an embedding structure with `fwctl_alloc_device()`, registers it, and later unregisters. Each userspace open allocates a `fwctl_uctx`; ioctl handling calls `info()` or `fw_rpc()` under registration locking. Unregistration nulls ops and waits for executing operations before returning.

## Dependencies
The header depends on the device model, cdevs, cleanup helpers, list/mutex/rwsem primitives, and `uapi/fwctl/fwctl.h` for userspace-visible device and RPC types.

## Integration Points
Drivers embed `struct fwctl_device` as the first member of their private structure. Userspace reaches the implementation through fwctl class devices and UAPI ioctls.

## Risks
Driver ops must not run indefinitely because unregister and hot unplug wait for them. The allocation macro enforces offset zero; violating the embedding pattern breaks casts. Returned RPC buffers must follow the documented freeing rules.

## Test/Build Signals
Build drivers using fwctl and verify static assertions. Runtime signals include open/close context lifecycle, info size negotiation, RPC request/response handling, hot-unplug while operations run, and module unload.
