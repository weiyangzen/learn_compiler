# Research: sources/linux/net/sched/act_bpf.c

## Purpose
This file implements the `bpf` traffic-control action. It runs classic BPF bytecode or eBPF `BPF_PROG_TYPE_SCHED_ACT` programs as tc actions and maps program return values into tc action results.

## Important APIs/Data Structures
- `tcf_bpf_act()` executes the attached BPF program.
- `tcf_bpf_init()` parses netlink attributes and creates/replaces actions.
- `tcf_bpf_cfg` temporarily owns program, bytecode, name, and eBPF/classic state.
- `act_bpf_ops` registers kind `"bpf"` with the tc action core.
- `tcf_bpf_init_from_ops()` handles classic BPF instructions; `tcf_bpf_init_from_efd()` handles eBPF file descriptors.

## Control Flow
Initialization parses `TCA_ACT_BPF_*` attributes, allocates or finds an action through the shared IDR API, validates the control action, requires exactly one of classic ops or eBPF fd, builds the program config, then swaps it into the action under lock with RCU publication. Execution updates stats, runs the program with MAC header adjustment at ingress, converts known return opcodes, uses the configured default for `TC_ACT_UNSPEC`, and counts drops for `TC_ACT_SHOT`.

## Dependencies
The file depends on BPF program APIs, tc action infrastructure, netlink parsing, RCU, per-net action state, and skb data-pointer execution helpers.

## Integration Points
The action registers via `tcf_register_action()` and is built by `CONFIG_NET_ACT_BPF`. It plugs into classifier action lists and can be dumped back to userspace with BPF ID/tag/name or classic instruction bytes.

## Risks
Replacement must wait for RCU before freeing old programs. Ingress MAC push/pull must be balanced. Return-code handling intentionally rejects unknown program results as `TC_ACT_UNSPEC`.

## Test/Build Signals
Build with `CONFIG_NET_ACT_BPF`. Runtime tests should attach classic and eBPF actions, replace programs, dump attributes, exercise ingress/egress execution, and verify drop/default return mapping.
