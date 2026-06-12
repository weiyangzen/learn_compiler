# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_unpriv.c

## Purpose
This file is a converted verifier fixture for unprivileged BPF behavior. It stresses pointer leakage, pointer arithmetic, stack spill/fill integrity, helper argument sanitization, tail calls, and Spectre mitigation insertion across `socket`, `tc`, and `tracepoint` programs.

## Important APIs/Data Structures
It defines `map_hash_8b` as a one-entry hash map for lookup/update helper tests and `map_prog1_socket` as a `BPF_MAP_TYPE_PROG_ARRAY` populated with auxiliary socket programs. The `BPF_SK_LOOKUP` macro builds a `struct bpf_sock_tuple` on stack and calls `bpf_sk_lookup_tcp`. Most functions are `__naked` inline assembly test programs annotated with `__description`, `__success`, `__failure_unpriv`, `__msg_unpriv`, `__retval`, and optional `__xlated_unpriv`.

## Control Flow
The file starts with auxiliary tail-call targets returning fixed values or looping through the prog array. Test programs then cover pointer returns, pointer comparisons, helper calls with leaked pointers, stack pointer corruption attempts, mixed pointer spills, socket reference acquisition and release paths, map value pointer writes, frame-pointer handling, and speculative execution cases. Each program is an isolated verifier case whose annotations encode expected privileged and unprivileged outcomes.

## Dependencies
It depends on `<linux/bpf.h>`, libbpf helper macros, kernel filter instruction macros, `bpf_misc.h`, `struct __sk_buff`, `struct bpf_sock`, and helpers such as `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_tail_call`, `bpf_trace_printk`, `bpf_get_hash_recalc`, `bpf_sk_lookup_tcp`, `bpf_sk_release`, and `bpf_skb_load_bytes_relative`.

## Integration Points
The selftest harness discovers each `SEC(...)` program and uses the verifier annotations to assert load success, load failure, return value, verifier log fragments, and translated instruction fragments. The prog-array map integrates the auxiliary programs into tail-call tests.

## Risks
Expected verifier messages are intentionally specific and can become brittle if verifier diagnostics change. The tests also rely on exact stack offsets, register state tracking, and conditional compilation around `SPEC_V1` and `SPEC_V4`, so compiler or verifier sanitization changes can alter outcomes.

## Test/Build Signals
Successful build requires BPF target compilation and availability of the verifier annotation macros. Runtime signal is the verifier accepting privileged-safe cases, rejecting unprivileged pointer leaks, preserving expected socket reference errors, and matching any `__xlated_unpriv` nospec/dead-code sanitization expectations.
