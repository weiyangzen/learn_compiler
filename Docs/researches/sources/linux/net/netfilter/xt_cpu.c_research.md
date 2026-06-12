# Research: sources/linux/net/netfilter/xt_cpu.c

## Purpose
`xt_cpu.c` implements the `cpu` xtables match. It lets rules select packets based on the CPU currently processing the packet.

## Important APIs/data structures
The match uses `struct xt_cpu_info`, whose main fields are the CPU number and inversion flag. `cpu_mt_check()` validates that the requested CPU is less than `nr_cpu_ids`; `cpu_mt()` compares `smp_processor_id()` with the configured CPU. `cpu_mt_reg` registers one `NFPROTO_UNSPEC` match.

## Control flow
Rule insertion validates the configured CPU. During packet traversal, `cpu_mt()` evaluates whether the current CPU equals the configured CPU and XORs the result with the `invert` flag. There is no per-rule dynamic allocation or destroy callback.

## Dependencies
The file depends on x_tables, skbuff infrastructure, SMP CPU identifiers, and module registration.

## Integration points
The module exposes aliases `ipt_cpu` and `ip6t_cpu`, so both IPv4 and IPv6 iptables userspace can request it. It is useful with CPU-affinity, RSS/RPS, or diagnostic rules.

## Risks
The current CPU is a processing detail, not a stable packet property; steering changes can alter rule behavior. CPU hotplug can make previously valid CPU IDs less meaningful even though validation uses the maximum possible CPU ID space.

## Test/build signals
Build requires xtables and CPU ID APIs. Functional tests should insert valid and invalid CPU rules, exercise inversion, and verify expected matches under controlled packet steering or single-CPU execution.
