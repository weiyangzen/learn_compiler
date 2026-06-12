# Research: sources/linux/include/linux/bpf_types.h

## Purpose
This internal registry header lists BPF program types, map types, and link types through macro invocations supplied by the includer. It is intentionally not included directly; headers or C files define `BPF_PROG_TYPE`, `BPF_MAP_TYPE`, and `BPF_LINK_TYPE` to generate declarations, tables, or switch data.

## Important APIs and Data Structures
- Program type entries map UAPI program types to internal operation names and user/kernel context types, including socket filter, TC, XDP, cgroup, LWT, sock_ops, sk_skb, sk_msg, flow dissector, tracing, LIRC, reuseport, sk_lookup, struct_ops, ext, LSM, syscall, and netfilter.
- Map type entries map UAPI map types to operation tables, including arrays, hash variants, prog/perf/cgroup arrays, local storage variants, trie, stack trace, map-in-map, devmap/cpumap/xskmap/sockmap, queue/stack, struct_ops, ringbuf, bloom filter, user ringbuf, arena, and instruction array.
- Link type entries map UAPI link types to internal names, including raw tracepoint, tracing, cgroup, iter, netns, XDP, netfilter, TCX, netkit, sockmap, perf event, kprobe multi, struct_ops, and uprobe multi.
- Entries are conditionally compiled based on `CONFIG_NET`, `CONFIG_CGROUP_BPF`, `CONFIG_BPF_EVENTS`, `CONFIG_BPF_LIRC_MODE2`, `CONFIG_INET`, `CONFIG_BPF_JIT`, `CONFIG_BPF_LSM`, `CONFIG_NETFILTER_BPF_LINK`, `CONFIG_PERF_EVENTS`, and related options.

## Control Flow
There is no runtime control flow in this header. Compile-time macro expansion by includers generates extern declarations or registry data. For example, `bpf.h` defines the macros to declare `*_prog_ops`, `*_verifier_ops`, map operation tables, or link handling structures.

## Dependencies
The header depends entirely on the includer providing the macro definitions and the relevant type names being visible where the expansion is used. Configuration options determine which entries are emitted.

## Integration Points
It is the central compile-time list tying UAPI BPF enum values to internal program ops, verifier ops, map ops, link ops, and context type conversion. It is consumed by BPF core declarations and implementation registries.

## Risks
Entry ordering and conditional availability must stay consistent with UAPI enum handling and syscall validation. Missing macro definitions or direct inclusion will break compilation. Adding a type requires ensuring all associated operation tables, verifier logic, and context conversion types exist under the same configuration guards.

## Test/Build Signals
Signals include allmodconfig-style builds across feature combinations, BPF syscall tests that enumerate program/map/link types, verifier tests for each program type, map operation tests, and disabled-feature tests confirming unsupported types are rejected cleanly.
