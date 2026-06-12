# Research: sources/linux/drivers/tee/qcomtee/qcomtee_object.h

## Purpose

This header defines the QCOMTEE object abstraction: object types, invocation argument types, invocation context, callback operation table, object lifetime API, and object iteration helpers. It is the main private object API used by the QCOMTEE driver.

## Important APIs/data structures

- `enum qcomtee_object_type` distinguishes QTEE-hosted, kernel callback, root, and null objects.
- `enum qcomtee_arg_type` distinguishes input/output buffers and input/output objects.
- `QCOMTEE_ARGS_PER_TYPE` and `QCOMTEE_ARGS_MAX` define protocol argument limits.
- `struct qcomtee_arg` stores one buffer or object argument, with `QCOMTEE_ARG_FLAGS_UADDR` for userspace buffers.
- `struct qcomtee_object_invoke_ctx` stores one invocation's TEE context, flags, current callback object, argument scratch array, shared buffers, SHM handles, and opaque data.
- `struct qcomtee_object_operations` defines callback object `release`, `dispatch`, and `notify` hooks.
- `struct qcomtee_object` is the refcounted object wrapper shared by all QCOMTEE object kinds.

## Control flow

The header defines the shape of object invocation. Callers allocate an invocation context, populate a null-terminated `qcomtee_arg` array, and call `qcomtee_object_do_invoke()`. During callbacks, the core stores callback arguments in `oic->u`, calls `dispatch`, and later optionally calls `notify` after the response is submitted. Iteration macros select arguments by type while preserving the global argument array order.

## Dependencies

It depends on Linux completion, kref, slab allocation, and workqueue facilities. The implementation is supplied by QCOMTEE `core.c`, while object operation implementations are supplied by user, memory, and primordial object files.

## Integration points

All QCOMTEE source files use these types. The generic `tee_param` conversion layer in `call.c` maps userspace parameters to `qcomtee_arg`. `core.c` maps objects to transport IDs and handles reference lifetimes. `user_obj.c` and `mem_obj.c` embed `struct qcomtee_object` in larger per-object structs.

## Risks

Refcount ownership rules differ by object type and call direction; callers must honor the documented transfer of callback input objects to QTEE on successful invocation. Static objects such as null, root, and primordial are intentionally not refcounted by `qcomtee_object_get()`. The fixed `QCOMTEE_ARGS_MAX + 1` scratch array assumes protocol limits remain aligned with `qcomtee_msg.h`.

## Test/build signals

Compile-time signals include clean inclusion by all QCOMTEE translation units. Runtime tests should cover object invocation with all argument types, callback dispatch plus notify, null/root/static object handling, callback object reference transfer, and object-name behavior for allocated and unnamed objects.
