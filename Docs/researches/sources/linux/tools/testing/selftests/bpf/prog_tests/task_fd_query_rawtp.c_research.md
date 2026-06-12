# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_fd_query_rawtp.c

## Purpose
This file tests `bpf_task_fd_query()` for a raw tracepoint attachment. It verifies returned FD type, tracepoint name, name-length reporting, NULL buffer handling, and short-buffer `ENOSPC` behavior.

## Important APIs/data structures
The test loads `./test_get_stack_rawtp.bpf.o` as `BPF_PROG_TYPE_RAW_TRACEPOINT`, opens raw tracepoint `sys_enter` with `bpf_raw_tracepoint_open`, and queries it using `bpf_task_fd_query`. Returned fields include `prog_id`, `fd_type`, `probe_offset`, `probe_addr`, and a name buffer.

## Control flow
`test_task_fd_query_rawtp()` loads the raw tracepoint program, opens `sys_enter`, queries with a full buffer and expects `BPF_FD_TYPE_RAW_TRACEPOINT` plus name `sys_enter`, queries with zero length and expects required length reporting, queries with NULL buffer and expects length reporting, then queries with a 3-byte buffer and expects `ENOSPC` plus truncated name `sy`.

## Dependencies
Dependencies include the compiled raw tracepoint BPF object, raw tracepoint support, `bpf_task_fd_query` syscall support, and the `sys_enter` raw tracepoint.

## Integration points
The test integrates raw tracepoint FD creation with task FD metadata querying for the current process.

## Risks
The object path is runtime-directory dependent. Name truncation behavior and returned length must match kernel API semantics exactly. The test does not explicitly close the raw tracepoint FD in the shown cleanup path, so ownership relies on process cleanup unless handled elsewhere.

## Test/build signals
Passing signals are successful object load, successful raw tracepoint open, correct fd type and name, correct length-only results for zero/NULL buffer cases, and `ENOSPC` with truncated buffer for the short-buffer case.
