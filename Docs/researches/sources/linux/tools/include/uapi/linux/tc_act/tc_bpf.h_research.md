# Research: sources/linux/tools/include/uapi/linux/tc_act/tc_bpf.h

## Purpose
This header defines the traffic-control BPF action UAPI used to attach BPF programs as tc actions.

## Important APIs/Data Structures
`struct tc_act_bpf` uses the shared `tc_gen` action header fields inherited from `pkt_cls.h`. Attribute IDs include bytecode length and bytecode, file descriptor, program name, flags, tag, and program ID. `TCA_ACT_BPF_MAX` marks the highest valid attribute.

## Control Flow
There is no executable flow. Userspace sends a tc action netlink message carrying a BPF program reference or instructions; the kernel loads or attaches it and executes the action during packet processing.

## Dependencies
It includes `<linux/pkt_cls.h>`, which supplies `tc_gen` and common action definitions.

## Integration Points
It integrates with rtnetlink tc action messages, BPF program loading, iproute2 `tc action bpf`, and classifier pipelines that invoke actions after packet matches.

## Risks
The action struct is tiny but ABI-sensitive. Consumers must distinguish classic instruction payloads from fd-based eBPF references and must treat tags/IDs as kernel-reported metadata rather than configuration authority.

## Test/Build Signals
Build signals are tc/BPF tool compilation. Runtime tests should add, dump, execute, and delete BPF actions using fd and name paths, then verify kernel-reported tag and ID fields.
