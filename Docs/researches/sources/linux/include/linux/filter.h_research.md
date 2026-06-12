# Research: sources/linux/include/linux/filter.h

## Purpose
This header defines the in-kernel classic BPF/eBPF filter, socket-filter, XDP redirect, BPF JIT, and BPF instruction construction interface.

## Important APIs/Data Structures
It defines BPF register aliases, internal opcodes, stack limits, many `BPF_*` instruction initializer macros, classic filter structures, `struct sk_filter`, `struct bpf_binary_header`, `struct bpf_prog_stats`, `struct bpf_redirect_info`, `struct bpf_net_context`, and skb data-end helpers. APIs include `bpf_prog_run`, `bpf_prog_run_pin_on_cpu`, `sk_filter`, `bpf_prog_create`, attach/detach helpers, JIT allocation/selection/free functions, XDP redirect helpers, and packet data pointer save/restore helpers.

## Control Flow
Programs are built from instruction macros or loaded from userspace, validated elsewhere, selected for interpreter or JIT runtime, then run against skb/XDP/socket contexts. Network context helpers manage per-CPU redirect state and flush lists around packet processing.

## Dependencies
It includes BPF, skb, workqueue, scheduling, capability, memory permission, kallsyms, VLAN, vmalloc, sockptr, u64 stats, qdisc, byteorder, and uapi filter headers.

## Integration Points
Socket filters, seccomp/classic BPF conversion, eBPF verifier/JIT, XDP, reuseport selection, netfilter BTF access, packet redirect maps, and perf/kallsyms JIT visibility integrate through this header.

## Risks
This is a security-critical boundary. Instruction encoding, context access sizing, packet data pointer invalidation, JIT memory permissions, and redirect state lifetime must remain exact to avoid verifier bypasses, memory corruption, or packet misrouting.

## Test/Build Signals
Build signals include networking, BPF, JIT, seccomp, and XDP configurations. Runtime signals include BPF selftests, socket filter tests, JIT hardening/kallsyms modes, XDP redirect tests, and skb data mutation tests.
