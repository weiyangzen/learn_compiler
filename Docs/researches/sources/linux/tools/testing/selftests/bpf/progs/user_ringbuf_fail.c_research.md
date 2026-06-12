# Research: sources/linux/tools/testing/selftests/bpf/progs/user_ringbuf_fail.c

## Purpose
This verifier-negative program checks invalid uses of user ring buffer dynptr drain callbacks. It validates that callback dynptrs are read-only in the right ways, cannot be released by ringbuf APIs, must not be reinitialized, and must be returned with valid callback return values.

## Important APIs and Data Structures
The maps are `user_ringbuf` and `ringbuf`. Callback functions exercise `struct bpf_dynptr *` handling. Helpers include `bpf_user_ringbuf_drain`, `bpf_dynptr_data`, `bpf_dynptr_from_mem`, `bpf_ringbuf_reserve_dynptr`, `bpf_ringbuf_submit_dynptr`, `bpf_ringbuf_discard_dynptr`, and `bpf_printk`. Each program has `__failure` with an expected verifier message.

## Control Flow
Each raw tracepoint program invokes `bpf_user_ringbuf_drain` with a callback that performs one forbidden operation: bad pointer offset, modified dynptr pointer dereference, write through dynptr data, null context access, submitting/discarding unowned dynptrs, invalid callback return, reinitialization, or passing a shifted dynptr pointer through a global call.

## Dependencies
The file depends on user ring buffer support, dynptr verifier tracking, and `bpf_misc.h` annotation macros.

## Integration Points
The verifier selftest runner loads each optional raw tracepoint section and compares the rejection reason with the embedded `__msg` text.

## Risks
Verifier diagnostic wording and register numbers are part of the assertions. Small verifier-state changes can require expected-message updates.

## Test/Build Signals
All annotated programs should compile and then fail verifier validation with their expected messages.
