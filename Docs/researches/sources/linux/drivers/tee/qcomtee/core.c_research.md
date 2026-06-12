# Research: sources/linux/drivers/tee/qcomtee/core.c

## Purpose

This file implements the core QCOMTEE object model and transport marshaling. It owns QTEE object reference counting, local callback object ID allocation, inbound and outbound message preparation/parsing, callback dispatch from secure world to kernel/userspace objects, and helper calls for obtaining client environment and service objects.

## Important APIs/data structures

- `qcomtee_object_root` is the static root object proxy for QTEE object ID `QCOMTEE_MSG_OBJECT_ROOT`.
- `qcomtee_object_get()` and `qcomtee_object_put()` provide RCU-aware lifetime management for non-static QCOMTEE objects.
- `qcomtee_object_user_init()` initializes kernel-hosted callback objects.
- `qcomtee_idx_erase()` removes locally hosted callback object IDs from the driver xarray.
- `qcomtee_object_do_invoke_internal()` is the transport loop that handles direct invokes, callbacks, async messages, and final result parsing.
- `qcomtee_object_do_invoke()` is the public checked entry point for invoking root or QTEE-hosted objects.
- `qcomtee_object_get_client_env()` and `qcomtee_object_get_service()` bootstrap service discovery through root/client-env objects.

## Control flow

Outgoing invocation starts by allocating inbound/outbound buffers, then `qcomtee_prepare_msg()` serializes buffers and object IDs into `struct qcomtee_msg_object_invoke`. Local callback objects receive non-secure IDs from `xa_local_objects`; QTEE-hosted objects use the remote ID stored in `object->info.qtee_id`; null and root have fixed IDs.

`qcomtee_object_invoke_ctx_invoke()` sends the shared buffer physical addresses to secure world using either the direct invoke SCM call or callback-response SCM call depending on `QCOMTEE_OIC_FLAG_BUSY`. If QTEE returns a normal result, `qcomtee_update_args()` copies output buffers back and turns returned object IDs into `qcomtee_object` instances. If QTEE returns `QCOMTEE_RESULT_INBOUND_REQ_NEEDED`, `qcomtee_fetch_async_reqs()` runs and `qcomtee_cb_object_invoke()` dispatches the callback object operation, then the loop sends the callback response.

When a QTEE-hosted object reaches zero references, release is queued on the QCOMTEE ordered workqueue. The release worker invokes the remote `QCOMTEE_MSG_OBJECT_OP_RELEASE` operation using the driver-owned async context and retries most transport failures.

## Dependencies

The file depends on Qualcomm SCM calls (`qcom_scm_qtee_invoke_smc()` and `qcom_scm_qtee_callback_response()`), QCOMTEE message definitions, QCOMTEE shared-memory buffer allocation, async request fetching, Linux xarray allocation, RCU, kref, and TEE context/device reference helpers.

## Integration points

`call.c` uses `qcomtee_object_do_invoke()` to service userspace object calls and feature discovery. `user_obj.c`, `mem_obj.c`, and `primordial_obj.c` provide callback object operations that this file dispatches. `qcomtee.h` exposes selected helpers to the rest of the QCOMTEE driver. The local callback object xarray is stored in `struct qcomtee`, which is attached to the generic `tee_device` driver data.

## Risks

Message count/index handling must stay consistent with the QTEE transport ABI; mismatched IB/OB/IO/OO ordering can corrupt a call. Callback object IDs are temporary references shared with QTEE, so error paths must release local IDs and object references only when ownership was not transferred. A likely defect candidate is the cleanup loop in the callback prepare failure path, which iterates input buffers while putting objects; this should be reviewed against intended input-object cleanup. The release worker retry loop can run indefinitely for persistent transport failures other than `-ENODEV`.

## Test/build signals

Build signals are successful compilation with Qualcomm SCM and QCOMTEE enabled. Runtime tests should exercise root registration, service lookup, buffer input/output, returned QTEE objects, local callback invocation, retain/release callbacks, and remote object release after userspace closes references. Fault-injection signals include failed buffer allocation, failed SCM calls, bad callback object IDs, and malformed returned object IDs.
