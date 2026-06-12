# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_fetch_add.c

## Purpose
This file targets `BPF_ADD | BPF_FETCH`, validating that atomic fetch-add returns the old memory value while storing the incremented value. It also checks verifier rejections for invalid source/destination registers and attempts to mutate read-only kernel memory from tracing programs.

## Important APIs/Data Structures
The tests use `BPF_ATOMIC_OP` with `BPF_DW` and `BPF_W`, stack stores/loads, `BPF_TRACE_FENTRY` metadata, `.kfunc = "bpf_fentry_test7"`, and verifier result fields including `.errstr` and `.errstr_unpriv`.

## Control Flow
The two smoke tests store `3`, atomically add `1`, verify that the source register receives `3`, reload the stack slot, and verify it became `4`. Negative tests then attempt fetch-add with frame pointer `r10` as the mutable source, an uninitialized source register, an uninitialized destination pointer, and a pointer to kernel memory loaded from fentry context.

## Dependencies
The tracing test depends on fentry attachment metadata and the verifier's model of kernel memory as read-only for BPF writes. Other tests depend only on stack-memory and register-initialization tracking.

## Integration Points
This file integrates atomic fetch-add validation with the verifier's read/write permissions for stack, frame pointer immutability, uninitialized register detection, and tracing context pointer rules.

## Risks
Error ordering is a risk because comments note that leak checks can appear before other logical failures. Tight matching of `.errstr` can break when verifier diagnostics are rearranged.

## Test/Build Signals
Good signals are `ACCEPT` for 32-bit and 64-bit smoke tests, `frame pointer is read only`, `!read_ok`, and `only read is supported` for the fentry kernel-memory write attempt.
