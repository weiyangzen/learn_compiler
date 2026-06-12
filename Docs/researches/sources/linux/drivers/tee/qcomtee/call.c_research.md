# Research: sources/linux/drivers/tee/qcomtee/call.c

## Purpose

This file is the Linux TEE framework front end for the Qualcomm TEE object interface. It implements the `tee_driver_ops` used by the generic TEE character device, translates userspace object-invoke and supplicant ioctls into QCOMTEE object calls, owns per-context QTEE object ID mappings, and registers the `qcomtee` platform driver.

## Important APIs/data structures

- `qcomtee_context_data` stores per-open-context IDRs for QTEE-hosted objects and pending supplicant requests.
- `qcomtee_context_add_qtee_object()`, `qcomtee_context_find_qtee_object()`, and `qcomtee_context_del_qtee_object()` manage userspace-visible object reference IDs for QTEE objects.
- `qcomtee_objref_to_arg()` and `qcomtee_objref_from_arg()` bridge `TEE_IOCTL_PARAM_ATTR_TYPE_OBJREF_*` parameters with `struct qcomtee_arg`.
- `qcomtee_object_invoke()` is the `TEE_IOC_OBJECT_INVOKE` backend.
- `qcomtee_supp_recv()` and `qcomtee_supp_send()` are the QCOMTEE supplicant receive/send backends.
- `qcomtee_ops` binds version, open, close, release, object invoke, and supplicant methods to the generic TEE core.

## Control flow

Opening `/dev/tee*` calls `qcomtee_open()`, which allocates `qcomtee_context_data`, initializes object/request IDRs and locks, and takes an extra TEE device reference because QTEE may retain context-owned callback objects. `qcomtee_object_invoke()` validates parameter counts and types, handles a userspace release operation specially, resolves either the root object or a context-owned QTEE object, converts TEE params to QCOMTEE args, invokes `qcomtee_object_do_invoke()`, then converts returned args back to TEE params and fills `arg->ret`.

Supplicant receive requires a meta value parameter containing an aligned userspace buffer pointer and size. It delegates request selection and parameter construction to `qcomtee_user_object_select()`. Supplicant send uses a meta output value carrying the request ID and delegates response conversion to `qcomtee_user_object_submit()`.

Driver probe allocates the QCOMTEE private object, shared-memory pool, TEE device, ordered async workqueue, and a driver-owned TEE context, then queries the QTEE version through the FeatureVersions service. Remove closes the driver context, unregisters the TEE device, destroys the workqueue, frees the shared memory pool, and releases private state.

## Dependencies

The file depends on the generic TEE core (`tee_device_alloc()`, `teedev_open()`, `tee_shm_pool_free()`), Linux IDR/mutex/RCU primitives, the QCOMTEE object core, QCOMTEE shared-memory pool allocation, user-object helpers, and memory-object helpers. The platform device is matched by the `"qcomtee"` platform ID rather than device tree in this file.

## Integration points

`qcomtee_desc` exposes this driver to the generic TEE subsystem. `qcomtee_object_invoke()` is called from `TEE_IOC_OBJECT_INVOKE` in `tee_core.c`. `qcomtee_supp_recv()` and `qcomtee_supp_send()` integrate user-object callbacks with the standard TEE supplicant ioctls. QTEE objects returned to userspace are stored in the per-context `qtee_objects_idr`; later object references are resolved back through that map.

## Risks

Object lifetime is delicate: QTEE objects need a context IDR reference, caller references, and asynchronous release handling. The conversion failure paths must undo acquired object references and suppress release notifications where userspace should not be notified. `qcomtee_root_object_check()` blocks privileged root operations and null credential registration from userspace; mistakes here could expose privileged QTEE operations. `qcomtee_get_qtee_feature_list()` silently returns on allocation or service lookup failures, so version reporting may fall back to zero without preventing probe.

## Test/build signals

Build coverage comes from enabling the QCOMTEE driver and generic TEE support. Runtime signals include a registered `/dev/tee*` with implementation ID `TEE_IMPL_ID_QTEE`, a probe log reporting `QTEE version`, successful `TEE_IOC_OBJECT_INVOKE` on root-derived objects, and supplicant round trips through `TEE_IOC_SUPPL_RECV`/`TEE_IOC_SUPPL_SEND`. Negative tests should cover rejected privileged root operations, invalid object IDs, too many parameters, and context close while callbacks are queued.
