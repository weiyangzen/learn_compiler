# Research: sources/linux/drivers/tee/tee_core.c

## Purpose

This file is the generic Linux TEE core character-device and client-bus implementation. It owns TEE device allocation/registration, per-open context lifetime, ioctl dispatch, parameter translation between userspace ABI and driver operations, shared-memory ioctl plumbing, in-kernel client helper APIs, and the `tee` client device bus.

## Important APIs/data structures

- `teedev_open()`, `teedev_close_context()`, `teedev_ctx_get()`, and `teedev_ctx_put()` manage `struct tee_context` lifetime.
- `tee_session_calc_client_uuid()` derives client UUIDs for login methods.
- `tee_ioctl_*()` functions implement version, SHM allocation/registration, session, invoke, object invoke, cancel, close, and supplicant ioctls.
- `params_from_user()`, `params_to_user()`, `params_to_supp()`, and `params_from_supp()` translate TEE ABI parameters.
- `tee_device_alloc()`, `tee_device_register()`, and `tee_device_unregister()` manage `struct tee_device` char devices.
- `tee_client_open_context()` and `tee_client_*()` wrappers expose in-kernel client APIs.
- `tee_bus_type` and `__tee_client_driver_register()` implement matching and registration for TEE client devices.

## Control flow

Module initialization registers the `tee` class, reserves 32 character-device minors, and registers the `tee` bus. A TEE provider calls `tee_device_alloc()` and `tee_device_register()` to publish `/dev/tee*` or `/dev/teepriv*`. Opening the device creates a context by calling provider `ops->open()`. Each ioctl validates user buffers, allocates kernel parameter arrays, imports shared-memory references as needed, delegates to the provider operation, copies results back, and releases temporary shared-memory references.

`tee_device_unregister()` removes the cdev, stops DMA heaps, drops the provider reference, waits until all users release the device, then clears the pool and drops the device object. In-kernel clients discover devices through `class_find_device()`, open contexts, and invoke provider operations directly through exported wrappers.

## Dependencies

The file depends on Linux cdev/device/class infrastructure, IDR, kref, credentials, user-copy helpers, SHA-1 for UUIDv5, DMA-buf heap helper hooks through `tee_private.h`, and the public TEE core ABI definitions.

## Integration points

Provider drivers such as QCOMTEE and TSTEE allocate devices through this file and supply `tee_driver_ops`. Userspace TEE libraries talk to this file through `TEE_IOC_*` ioctls. `tee_shm.c` provides shared-memory handles used by parameter translation. Client drivers bind on `tee_bus_type` using UUID modaliases.

## Risks

Ioctl size arithmetic and parameter translation are security-critical because userspace controls counts, attributes, and pointers. Shared-memory references must be dropped on every exit path. `tee_device_get()`/`put()` and context krefs must prevent provider teardown while operations are active. Object-reference parameters are passed to provider drivers, so generic validation is limited to ABI shape and providers must enforce object semantics.

## Test/build signals

Build signals include successful `CONFIG_TEE` compilation and module namespace imports for DMA_BUF and DMA_BUF_HEAP. Runtime signals include `/dev/tee*` creation, valid `TEE_IOC_VERSION`, SHM allocate/register fds, session open/invoke/close, object invoke where supported, supplicant receive/send where supported, and clean provider unregister while contexts and SHM fds are open. Negative tests should cover malformed ioctl buffer lengths, invalid parameter attributes, invalid SHM IDs, and user-copy failures.
