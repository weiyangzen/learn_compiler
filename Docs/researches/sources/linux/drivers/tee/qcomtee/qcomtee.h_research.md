# Research: sources/linux/drivers/tee/qcomtee/qcomtee.h

## Purpose

This header is the private integration contract for the QCOMTEE driver. It ties together the TEE device state, per-context state, object-reference flags, shared-memory buffer helpers, invocation entry points, and the user, primordial, and memory object APIs.

## Important APIs/data structures

- `struct qcomtee` stores the registered `tee_device`, shared-memory pool, driver-owned context, current async invocation context, workqueue, local object xarray, ID cursor, and QTEE version.
- `QCOMTEE_OBJREF_FLAG_TEE`, `QCOMTEE_OBJREF_FLAG_USER`, and `QCOMTEE_OBJREF_FLAG_MEM` classify OBJREF parameters crossing the userspace ABI.
- `struct qcomtee_context_data` stores QTEE object IDR state and supplicant request state for one TEE context.
- `struct qcomtee_user_object_request_data` is returned to supplicant receive callers.
- Function prototypes expose object conversion, invocation, request, shared-memory, and memory-object mapping helpers.

## Control flow

The header itself has no executable control flow, but it defines the data routes used by the QCOMTEE implementation: userspace OBJREF parameters are classified by flags, context-local QTEE objects are kept in `qtee_objects_idr`, callback requests are queued in `reqs_list` and `reqs_idr`, and shared invocation buffers are allocated per `qcomtee_object_invoke_ctx`.

## Dependencies

It includes Linux kobject and TEE core definitions plus the QCOMTEE message and object headers. The declarations depend on IDR, list, completion, mutex, xarray, and TEE types provided transitively by the included kernel headers.

## Integration points

Every QCOMTEE C file in this group includes this header. `call.c` uses the context and conversion declarations, `core.c` uses the main device state and buffer helpers, `shm.c` implements the buffer/pool helpers, and `user_obj.c`/`mem_obj.c` implement the object conversion APIs declared here.

## Risks

The OBJREF flags are part of the userspace-visible ABI for QCOMTEE object references. Changing flag values or semantics would break object conversion. `struct qcomtee_context_data` is shared by object calls, supplicant calls, and close/release paths; locking comments need to remain accurate if fields are extended. The single `qcomtee->oic` for async release work is shared driver state and should remain constrained to ordered workqueue use.

## Test/build signals

Header coverage is mostly compile-time: all QCOMTEE translation units should build with consistent prototypes and struct layouts. ABI-oriented runtime signals include correct round trips for TEE, USER, and MEM object references and clean context teardown with no pending request or object ID leaks.
