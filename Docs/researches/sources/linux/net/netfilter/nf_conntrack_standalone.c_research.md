# Research: sources/linux/net/netfilter/nf_conntrack_standalone.c

## Purpose
This file implements the standalone conntrack module lifecycle, per-network-namespace setup/teardown, procfs views, sysctl registration, and module parameters for the core conntrack subsystem.

## Important APIs/Data Structures
- `nf_conntrack_pernet_init()` and `nf_conntrack_pernet_exit()` create and destroy per-net conntrack state.
- `print_tuple()` formats tuple fields for procfs and is exported.
- `ct_seq_ops` iterates the conntrack hash table under RCU for `/proc/net/nf_conntrack`.
- `ct_cpu_seq_ops` prints per-CPU statistics for `/proc/net/stat/nf_conntrack`.
- `nf_ct_sysctl_table` defines conntrack sysctls for limits, accounting, events, timestamps, protocol timeouts, and TCP behavior knobs.
- `nf_conntrack_standalone_init_sysctl()` duplicates the sysctl template and binds entries to per-net storage.

## Control Flow
Module init starts conntrack core initialization, registers a global `net/nf_conntrack_max` sysctl, completes core init, and registers pernet operations. Per-net init sets checksum validation on, registers per-net sysctls, creates procfs entries, initializes conntrack net state, and optionally enables IPv4/IPv6 hooks when `enable_hooks` is set. Exit reverses hooks, procfs, sysctls, and conntrack cleanup in batch.

Proc iteration obtains the hash table, walks nulls lists with restart detection, skips reply-direction tuplehashes, kills GC-eligible entries, formats tuples, timeout, proto-specific state, accounting, reply/assured/offload flags, mark, secctx, zone, timestamp delta, and use count.

## Dependencies
Dependencies include procfs, seq_file, sysctl, pernet operations, conntrack core/helper/expect/acct/timestamp/zone APIs, protocol trackers, security context APIs, and optional flowtable/SCTP/GRE/IPv6 features.

## Integration Points
This is the module entry point for conntrack. It calls protocol per-net initializers indirectly through core setup and sysctl binding, uses `nf_ct_netns_get/put()` when hooks are forced, and exposes sysctls consumed by protocol tracker files.

## Risks
Sysctl table duplication must bind every per-net pointer correctly and free it on failure. Proc iteration races with hash resize and GC, handled with RCU/nulls restarts and refcount checks. Non-init namespaces get read-only global limit sysctls. Optional config blocks affect table shape, guarded by `BUILD_BUG_ON`.

## Test/Build Signals
Tests should cover module load/unload, per-net namespace creation/destruction, `enable_hooks`, procfs output with IPv4/IPv6/TCP/UDP/GRE/SCTP entries, sysctl read/write for protocol timeouts and TCP knobs, hash resize sysctl, timestamp/accounting display, and optional config builds.
