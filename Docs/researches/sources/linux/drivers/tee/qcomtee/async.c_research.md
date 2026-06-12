# Research: sources/linux/drivers/tee/qcomtee/async.c

## Purpose
`async.c` parses and processes asynchronous messages returned in Qualcomm TEE object invocation buffers. Its current supported operation is release of QCOMTEE object IDs after a direct invocation or callback request.

## Important APIs/Data Structures
Important structures are `struct qcomtee_async_msg_hdr` with protocol version and operation, and `struct qcomtee_async_release_msg` with a counted object ID array. The public function is `qcomtee_fetch_async_reqs()`. Helpers include `qcomtee_get_async_buffer()` and `async_release()`. Version macros define protocol 1.0 through current 1.2.

## Control Flow
`qcomtee_get_async_buffer()` selects the unused tail of the outbound message buffer: the full buffer for non-busy direct invocation, or the aligned space after callback request input/output buffer arguments. `qcomtee_fetch_async_reqs()` walks aligned async messages until it reaches zeroed unused space, rejects major-version mismatches, dispatches `QCOMTEE_MSG_OBJECT_OP_RELEASE`, advances by aligned consumed size, and finally zeroes the whole async buffer. `async_release()` erases each object ID from the invocation context index and drops the object reference.

## Dependencies
It depends on `qcomtee.h` for invocation context, buffers, message callback layout, object operations, alignment helpers, object index erase, and object reference release.

## Integration Points
Other QCOMTEE call paths invoke `qcomtee_fetch_async_reqs()` after QTEE returns data in the outbound buffer. Object lifetime management integrates with the qcomtee object table through `qcomtee_idx_erase()` and `qcomtee_object_put()`.

## Risks
The parser trusts `counts` when computing `struct_size()` and does not use the `size` argument in `async_release()` to bound-check the release array, so malformed secure-world messages could overrun the async buffer parsing contract. Major-version mismatches stop processing. The final `memzero_explicit()` prevents replaying stale async requests and must not be removed.

## Test/Build Signals
Runtime signals include release messages dropping object references exactly once, no repeated releases after buffer zeroing, correct offset calculation for direct versus callback invocations, graceful stop on unsupported operations or version mismatch, and build linkage with qcomtee object/message helpers.
