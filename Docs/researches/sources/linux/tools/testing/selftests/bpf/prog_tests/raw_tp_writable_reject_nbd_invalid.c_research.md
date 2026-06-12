# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_reject_nbd_invalid.c

## Purpose
This test verifies that a writable raw tracepoint program that reads beyond the valid `struct nbd_request` context is rejected when attaching to the `nbd_send_request` tracepoint.

## Important APIs/data structures
- Inline `struct bpf_insn program[]` loads the tracepoint buffer pointer and reads one byte at `sizeof(struct nbd_request)`.
- Uses `bpf_prog_load(BPF_PROG_TYPE_RAW_TRACEPOINT_WRITABLE, ...)` and `bpf_raw_tracepoint_open()`.
- A verifier log buffer is supplied through `bpf_prog_load_opts`.

## Control flow
The program is loaded as a writable raw tracepoint program. Load success is expected because tracepoint-specific bounds are enforced at attach time. The test then attempts to open `nbd_send_request` with the program fd and expects the attach/open operation to fail.

## Dependencies
Requires Linux NBD tracepoint metadata, raw tracepoint writable program support, and raw BPF instruction macros from `bpf_util.h`.

## Integration points
The test uses raw BPF instructions rather than a skeleton. It targets the kernel's tracepoint BTF/context validation for writable raw tracepoints.

## Risks
If the NBD tracepoint is unavailable or renamed, the test behavior changes. A future verifier that rejects earlier at load time would require corresponding assertion changes.

## Test/build signals
Pass requires the BPF program to load and `bpf_raw_tracepoint_open("nbd_send_request", ...)` to fail.
