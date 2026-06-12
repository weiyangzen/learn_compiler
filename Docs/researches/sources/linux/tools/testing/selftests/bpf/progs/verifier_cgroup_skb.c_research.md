# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_cgroup_skb.c

## Purpose
This verifier file checks context access rules for `cgroup/skb` programs. It covers direct packet reads and invalid or valid access to selected `__sk_buff` metadata fields.

## Important APIs and Data Structures
Programs include `test_1_for_cgroup_skb` through `test_4_for_cgroup_skb`, plus metadata access tests for `tc_classid`, `data_meta`, `flow_keys`, `napi_id`, and `tstamp`. Annotations describe expected successes, failures, return values, and invalid context access messages.

## Control Flow
Each program performs a specific read or write against packet data or skb context fields. Packet read cases validate direct access behavior; metadata cases verify which `__sk_buff` offsets are allowed in cgroup skb context.

## Dependencies
The source depends on cgroup skb program type verification and the `__sk_buff` context layout from Linux BPF UAPI.

## Integration Points
The verifier runner loads each `cgroup/skb` section and checks access validation against annotations.

## Risks
Context field permissions are program-type-specific and can change as new fields become available. Expected offset numbers are ABI-sensitive.

## Test/Build Signals
Expected signals are success for allowed packet/timestamp accesses and verifier rejection for disallowed context fields.
