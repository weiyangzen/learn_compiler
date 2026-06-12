# Research: sources/linux/include/net/tc_act/tc_bpf.h

## Purpose
Defines the internal representation for the traffic-control BPF action.

## Important APIs/data structures
`struct tcf_bpf` embeds `struct tc_action`, an RCU-protected `struct bpf_prog *filter`, either a BPF file descriptor or classic filter op count, raw `sock_filter` operations, and an optional program name. `to_bpf()` casts a generic action to this private type.

## Control flow
TC action code stores BPF program state in `struct tcf_bpf`; action execution later dereferences the program and runs it against an skb. Configuration paths populate either modern eBPF or classic BPF fields.

## Dependencies
Includes `linux/filter.h` and `net/act_api.h`, tying it to BPF program objects, classic socket filters, RCU, and generic TC action infrastructure.

## Integration points
Used by the `act_bpf` implementation and by TC classifier/action offload or dump paths that need to inspect BPF action state.

## Risks
The BPF program pointer is RCU-protected, so replacement and execution must observe RCU lifetime. The union distinguishes fd-based configuration from classic op counts; mixing those modes would corrupt interpretation.

## Test/build signals
Build signals come from `CONFIG_NET_ACT_BPF`. Runtime coverage includes `tc action bpf`, BPF verifier/load failures, action replacement, and packet processing through BPF TC actions.
