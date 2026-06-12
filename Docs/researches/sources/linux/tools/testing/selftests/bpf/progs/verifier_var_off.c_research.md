# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_var_off.c

## Purpose
This verifier fixture tests variable-offset access to contexts and stack memory. It distinguishes privileged and unprivileged stack access rules and validates bounds checks for direct and helper-mediated variable stack pointers.

## Important APIs/Data Structures
It defines `map_hash_8b` for helper-call tests and uses raw assembly against `lwt_in`, `cgroup/skb`, `socket`, and `sockops` contexts. Important helpers include `bpf_map_lookup_elem` and `bpf_getsockopt`.

## Control Flow
The tests derive variable offsets from context fields, mask them into small ranges, add them to context or frame pointers, and then read, write, or pass them to helpers. Some cases intentionally leave max bounds unbounded, exceed lower or upper stack limits, or clobber spilled pointer state. Successful privileged cases check that bounded variable stack writes maintain stack depth and can be read back.

## Dependencies
Dependencies include BPF context layouts for `__sk_buff` and `bpf_sock_ops`, verifier variable-offset range tracking, stack initialization metadata, and `bpf_misc.h` annotations such as `__log_level` and `__msg`.

## Integration Points
The programs integrate into the verifier selftest suite as isolated policy checks for variable-offset stack access. They also validate selftest log matching for `stack depth 16`.

## Risks
The distinction between privileged and unprivileged rules is intentional and easy to regress. Diagnostic text and exact stack-depth logging are brittle, especially if verifier range analysis changes.

## Test/Build Signals
Passing tests require context variable-offset access to fail, bounded privileged stack access to pass, unprivileged variable stack access to fail, and out-of-bound helper reads/writes to produce the annotated verifier errors.
