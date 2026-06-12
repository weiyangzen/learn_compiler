# Research: sources/linux/drivers/tee/qcomtee/qcomtee_msg.h

## Purpose

This header defines the Qualcomm TEE transport message ABI used by the QCOMTEE driver. It describes object IDs, operation IDs, message layouts, argument ordering/count encoding, buffer offsets, result codes, and result-code conversion for callback responses.

## Important APIs/data structures

- `QCOMTEE_MSG_OBJECT_NS_BIT` marks object IDs hosted by the non-secure kernel.
- `QCOMTEE_MSG_OBJECT_NULL` and `QCOMTEE_MSG_OBJECT_ROOT` are fixed transport object IDs.
- `union qcomtee_msg_arg` stores either buffer offset/size or object ID.
- `struct qcomtee_msg_object_invoke` is the inbound direct-invocation message.
- `struct qcomtee_msg_callback` is the outbound callback-request/response message.
- `QCOMTEE_MASK_IB`, `QCOMTEE_MASK_OB`, `QCOMTEE_MASK_IO`, and `QCOMTEE_MASK_OO` encode per-type argument counts.
- Inline helpers compute counts, argument indexes, aligned buffer offsets, and initialize counts.
- `qcomtee_msg_set_result()` maps Linux errors and user-defined positive errors to QTEE callback result codes.

## Control flow

The header supplies inline mechanics rather than standalone flow. `qcomtee_msg_init()` builds the count nibbles from cumulative argument indexes. The `qcomtee_msg_for_each_*` macros iterate message arguments in the required order: input buffers, output buffers, input objects, then output objects. `qcomtee_msg_set_result()` is called before returning a callback response and translates zero, negative transport errors, and positive user errors into QTEE result space.

## Dependencies

This file depends on Linux bitfield helpers and QCOMTEE object argument constants from the including code. It encodes protocol details consumed by `core.c`, `call.c`, `shm.c`, and `primordial_obj.c`.

## Integration points

`core.c` uses these definitions to serialize and parse both inbound and outbound buffers. `shm.c` uses `qcomtee_msg_buffer_args()` and alignment helpers to size shared buffers. `call.c` uses operation constants for release/root permission checks and feature-version queries.

## Risks

This is protocol ABI surface. Any change to object IDs, count nibble layout, argument ordering, alignment, or error-code mapping must match QTEE firmware. `qcomtee_msg_init()` accepts cumulative indexes and computes differences; callers must pass indexes in the expected cumulative order. The documented acronym text has a small wording ambiguity for object vs buffer input/output, but the code and masks define the authoritative ordering.

## Test/build signals

Build signals are compilation of all QCOMTEE marshal paths. Runtime validation should include calls with mixed IB/OB/IO/OO arguments, maximum per-type counts, output buffer size shrinkage, callback error propagation for `-ENOMEM`, `-ENODEV`, `-ENOSPC`, `-EINVAL`, and positive user-defined errors.
