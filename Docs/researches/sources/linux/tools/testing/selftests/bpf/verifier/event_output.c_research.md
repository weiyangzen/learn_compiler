# Research: sources/linux/tools/testing/selftests/bpf/verifier/event_output.c

## Purpose
This file checks that `bpf_perf_event_output` is accepted across multiple program types when called with a stack data buffer and a perf event output map.

## Important APIs/Data Structures
The shared `__PERF_EVENT_INSNS__` macro stores an 8-byte payload on the stack, loads a map FD, sets flags and size arguments, and calls `BPF_FUNC_perf_event_output`. Test metadata uses `.fixup_map_event_output`, `.prog_type`, `.expected_attach_type`, `.result`, and `.retval`.

## Control Flow
Every case runs the same instruction sequence: prepare `tt.tmp = 5` on stack, pass context, event map, flags `0`, data pointer, and size `8` to the helper, then return `1`.

## Dependencies
The file depends on helper prototype availability for SOCK_OPS, SCHED_CLS, LWT_OUT, XDP, SOCKET_FILTER, SK_SKB, CGROUP_SKB, CGROUP_DEVICE, CGROUP_SYSCTL, and CGROUP_SOCKOPT with setsockopt attach type.

## Integration Points
It integrates the perf event output helper with many program-type contexts and the verifier's stack pointer/data-size checking.

## Risks
Program-type helper allowlists are the main risk. Adding or removing helper support for a program type changes acceptance even though the instruction sequence is unchanged.

## Test/Build Signals
All listed program types should accept and return `1`, with map fixup applied at the shared map-load instruction.
