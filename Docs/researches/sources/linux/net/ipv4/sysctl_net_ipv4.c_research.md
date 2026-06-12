# Research: sources/linux/net/ipv4/sysctl_net_ipv4.c

## Purpose

`sysctl_net_ipv4.c` registers and implements `/proc/sys/net/ipv4` sysctl controls for IPv4, TCP, UDP, ICMP, FIB, ping sockets, and related networking features. It provides validation handlers for controls that cannot be represented by plain integer min/max handlers and wires global and per-network-namespace sysctl tables into the kernel sysctl subsystem.

The file is configuration surface rather than packet datapath. Its behavior affects many datapath modules by updating fields in `struct net->ipv4` and global IPv4/TCP/UDP variables.

## Important APIs and Data Structures

- `ipv4_table[]`: global init-namespace table for non-netns or globally shared IPv4 entries such as inet peer limits, TCP/UDP memory vectors, netlabel CIPSO settings, available ULP list, and FIB sync memory.
- `ipv4_net_table[]`: main per-network-namespace table for ICMP, ping, raw/TCP/UDP, TCP behavior, port ranges, FIB multipath, hash sizing, and many feature-specific knobs.
- `struct ctl_table`: each entry defines `procname`, data pointer, size, mode, handler, and optional min/max fields.
- Custom validation/update handlers include `ipv4_local_port_range()`, `ipv4_privileged_ports()`, `ipv4_ping_group_range()`, `ipv4_fwd_update_priority()`, congestion-control string handlers, `proc_tcp_fastopen_key()`, `proc_tfo_blackhole_detect_timeout()`, hash-entry reporting handlers, and FIB multipath hash policy/field/seed handlers.
- Helper state defines bounds and masks, such as port range minima/maxima, TTL bounds, TCP retry limits, SACK/window scaling bounds, hash-entry limits, PLB limits, ECN mode maximum, and ICMP extension masks.
- `ipv4_sysctl_ops` and `sysctl_ipv4_init()` connect the tables to pernet lifecycle and initcall registration.

## Control Flow

Initialization starts in `sysctl_ipv4_init()`. It registers `ipv4_table[]` under `net/ipv4` for `init_net`, initializes the random FIB multipath seed when multipath support is enabled, and registers `ipv4_sysctl_ops` as a pernet subsystem. For each network namespace, `ipv4_sysctl_init_net()` chooses the shared `ipv4_net_table[]` for `init_net` or duplicates it for child namespaces. In child namespaces it rebases each data pointer from `init_net` to the current `struct net`; entries without a data pointer are made read-only. It then registers the table under `net/ipv4`, allocates the large reserved-port bitmap, and initializes the namespace multipath seed. `ipv4_sysctl_exit_net()` frees the bitmap, unregisters the table, and frees duplicated tables.

Simple sysctls use generic handlers such as `proc_dointvec`, `proc_dointvec_minmax`, `proc_dou8vec_minmax`, `proc_douintvec_minmax`, `proc_dointvec_jiffies`, `proc_dointvec_ms_jiffies`, `proc_doulongvec_minmax`, `proc_dostring`, and `proc_do_large_bitmap`.

Custom control flows handle consistency beyond min/max checks. `ipv4_local_port_range()` snapshots the current range, parses a two-int update, rejects inverted ranges or overlap with privileged ports, and commits through `set_local_port_range()`, which warns once if start/end parity is the same. `ipv4_privileged_ports()` rejects unprivileged-port changes that would overlap the local ephemeral range. `ipv4_ping_group_range()` maps userspace gids through the current user namespace, validates kgids, and updates the stored range under a seqlock.

TCP string/list controls allocate temporary buffers, query TCP core helpers, and optionally commit changes: congestion-control default, available algorithms, allowed algorithms, available ULPs, and Fast Open keys. `proc_tcp_fastopen_key()` formats current key material, parses one or two user keys in four-word hexadecimal form, and calls `tcp_fastopen_reset_cipher()`. `proc_tfo_blackhole_detect_timeout()` resets the active-disable counter after a successful timeout update.

FIB multipath handlers validate policy/field/seed writes and call `call_netevent_notifiers(NETEVENT_IPV4_MPATH_HASH_UPDATE, net)` so route users can react. `proc_fib_multipath_hash_seed()` exposes the user seed while storing both user seed and effective hash seed. Forward-priority updates similarly notify `NETEVENT_IPV4_FWD_UPDATE_PRIORITY_UPDATE`.

## Dependencies

The file depends on the sysctl core, network namespaces, TCP/UDP/ICMP/FIB/ping/protocol headers, netlabel CIPSO when enabled, netevent notifications, user namespace gid mapping, seqlocks, dynamic allocation, and numerous sysctl variables defined in other IPv4/TCP/UDP modules.

Many table entries are conditional on build options, including `CONFIG_NETLABEL`, `CONFIG_NET_L3_MASTER_DEV`, `CONFIG_SYN_COOKIES`, `CONFIG_IP_ROUTE_MULTIPATH`, and `CONFIG_IP_MULTICAST`. The handlers also call into TCP congestion-control registration, TCP Fast Open crypto state, TCP ULP listing, FIB multipath hashing, and UDP/TCP hash table state.

## Integration Points

- `/proc/sys/net/ipv4/*` userspace reads and writes enter through the registered `ctl_table` handlers in this file.
- TCP consumes updated namespace fields for syncookies, ECN, SACK, timestamps, Fast Open, retries, pacing, PLB, buffers, congestion control, ULP, receive-window policy, and many other behaviors.
- UDP consumes memory minima and hash table sizing controls.
- ICMP consumes echo, rate, extension, and source-address controls.
- Ping sockets consume `ping_group_range`, with gid conversion tied to the active user namespace.
- FIB/route code consumes multipath hash policy/fields/seed, forwarding priority, FIB notification settings, PMTU policy, and port/bind settings.
- Network namespace lifecycle uses `register_pernet_subsys()` so each namespace gets the correct table data pointers and cleanup.

## Risks

- Pointer rebasing for child network namespaces is broad and depends on table data pointers originally targeting `init_net`. Incorrect table entries can point to the wrong namespace or to global data unintentionally.
- Many sysctls directly influence security-sensitive behavior: local/privileged port ranges, nonlocal bind, syncookies, route-local forwarding interactions in other files, ICMP behavior, TCP authentication-adjacent Fast Open key material, and ping group permissions.
- Custom parsers must preserve strict validation. Fast Open key parsing, gid mapping, port range overlap checks, and multipath field masks are especially sensitive to malformed userspace input.
- Some writes trigger side effects beyond storing an integer, such as netevent notifications, Fast Open cipher reset, TFO blackhole counter reset, or multipath seed recomputation. Omitting those side effects would leave other subsystems stale.
- Table mode changes for non-init namespaces are policy-sensitive; exposing writable global or unsupported controls in unprivileged namespaces would be a containment risk.
- Large bitmap allocation for `ip_local_reserved_ports` must be paired with pernet cleanup.

## Test and Build Signals

- Build coverage should include variants for `CONFIG_NETLABEL`, `CONFIG_NET_L3_MASTER_DEV`, `CONFIG_SYN_COOKIES`, `CONFIG_IP_ROUTE_MULTIPATH`, and `CONFIG_IP_MULTICAST`.
- Sysctl smoke tests should verify that `net/ipv4` registration succeeds in `init_net` and child namespaces, child namespace values are independent where expected, and namespace teardown frees registered tables and reserved-port bitmaps.
- Validation tests should cover invalid/inverted local port ranges, overlap with privileged ports, invalid ping gids, malformed Fast Open keys, out-of-range TCP/ICMP values, multipath hash field masks, and read-only entries in non-init namespaces.
- Side-effect tests should observe netevent notifications for FIB multipath and forwarding-priority updates, Fast Open cipher replacement after key writes, and reset of TFO active-disable count after blackhole timeout writes.
- Runtime signals are visible through `/proc/sys/net/ipv4/*` reads/writes and through downstream behavior changes in TCP, UDP, ICMP, route/FIB, and ping socket tests.
