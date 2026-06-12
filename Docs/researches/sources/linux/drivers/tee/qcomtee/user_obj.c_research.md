# Research: sources/linux/drivers/tee/qcomtee/user_obj.c

## Purpose

This file implements QCOMTEE user objects, which allow userspace supplicants to host callback objects that QTEE can invoke. It manages user object wrappers, per-context request queues, conversion between callback arguments and TEE supplicant parameters, and response submission.

## Important APIs/data structures

- `struct qcomtee_user_object` embeds `qcomtee_object` and records owning `tee_context`, userspace object ID, and release-notification preference.
- `enum qcomtee_req_state` tracks queued, processing, and processed supplicant requests.
- `struct qcomtee_ureq` stores one QTEE-to-userspace request, its args, result, list node, ID, and completion.
- `qcomtee_user_param_to_object()` and `qcomtee_user_param_from_object()` convert `QCOMTEE_OBJREF_FLAG_USER` OBJREFs to/from callback objects.
- `qcomtee_user_object_select()` backs supplicant receive.
- `qcomtee_user_object_submit()` backs supplicant send.

## Control flow

When QTEE invokes a user object, `qcomtee_user_object_dispatch()` allocates a request, queues it in the owning context under `reqs_lock`, wakes the supplicant completion, and waits killably/freezably for userspace to submit a response. If interrupted while userspace is processing the request, the request ID is replaced with `empty_ureq` so stale submissions fail without reusing the ID.

Supplicant receive loops until a queued request exists, validates available parameter slots and user buffer space, marks the request processing, converts QCOMTEE args into TEE params, and returns object ID, request ID, operation, and parameter count. Release notifications are delivered as requests that do not require a response. Supplicant send dequeues by request ID, validates and copies returned output buffers/objects into the original QCOMTEE args, records the result, and completes the waiter.

Object release optionally queues a release notification for userspace, then drops the context reference taken when the user object was created.

## Dependencies

The file depends on QCOMTEE object and OBJREF conversion helpers, generic TEE context references, Linux IDR/list/completion/mutex primitives, and userspace copy helpers. It shares `qcomtee_context_data` with `call.c`.

## Integration points

`call.c` calls `qcomtee_user_object_select()` and `qcomtee_user_object_submit()` from `TEE_IOC_SUPPL_RECV` and `TEE_IOC_SUPPL_SEND`. `core.c` calls the user object operation table through callback dispatch. `qcomtee_objref_to_arg()` and `qcomtee_objref_from_arg()` use this file for user OBJREF conversion.

## Risks

Concurrent close, interrupted dispatch, and userspace response races are the main hazards. `empty_ureq` prevents ID reuse after an abandoned processing request, but stale userspace must still receive `-EINVAL`. Argument conversion failure paths must undo exported object references and suppress notifications where QTEE did not receive an object. Supplicant-provided output buffer sizes are bounded, but the original request order must be preserved exactly.

## Test/build signals

Runtime tests should create a user object, trigger QTEE callback dispatch, receive the request in userspace, return output buffers and output objects, and verify the original invocation resumes. Additional tests should close the context with queued and processing requests, interrupt a waiting invoke thread, submit stale request IDs, handle release notifications, and validate rollback for invalid parameter counts or buffer sizes.
