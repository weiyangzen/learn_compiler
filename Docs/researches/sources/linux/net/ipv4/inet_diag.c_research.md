# Research: sources/linux/net/ipv4/inet_diag.c

## Purpose

`inet_diag.c` implements SOCK_DIAG/INET_DIAG netlink support for monitoring and controlling INET and INET6 transport sockets. It dispatches requests to per-protocol diagnostic handlers, fills common socket diagnostic messages and attributes, validates/runs inet_diag bytecode filters, supports exact lookup, dump, destroy commands, legacy TCPDIAG compatibility, and optional BPF socket storage reporting.

## Important APIs/Data Structures

- Exported APIs include `inet_diag_msg_common_fill()`, `inet_diag_msg_attrs_fill()`, `inet_sk_diag_fill()`, `inet_diag_bc_sk()`, `inet_diag_register()`, and `inet_diag_unregister()`.
- `inet_diag_table` is an RCU-protected array indexed by protocol number and populated by protocol-specific `struct inet_diag_handler` instances.
- `struct inet_diag_entry` is the local match representation used by bytecode filters; it carries source/destination addresses, ports, family, device index, mark, user locks, and optional cgroup id.
- Netlink request state is carried through `struct inet_diag_dump_data`, including parsed request attributes, bytecode filter attributes, flags indicating which socket fields are needed, and optional BPF storage dump state.

## Control Flow

- `inet_diag_lock_handler()` validates the protocol number, autoloads a diagnostic module if needed, takes an RCU snapshot of the handler, and pins its module owner. `inet_diag_unlock_handler()` releases the module.
- Exact commands pass through `inet_diag_cmd_exact()`, parse attributes, resolve protocol, lock the handler, and call either `dump_one()` for `SOCK_DIAG_BY_FAMILY` or `destroy()` for `SOCK_DESTROY`.
- Dump commands allocate callback data in `inet_diag_dump_start()`, parse attributes, audit bytecode with `inet_diag_bc_audit()`, set up BPF storage diagnostics if requested, and then repeatedly call the protocol handler's `dump()` via `__inet_diag_dump()`.
- `inet_sk_diag_fill()` builds one netlink response. It fills common addresses and cookies, requested attrs, memory info, timer state, congestion-control name/info, protocol-specific info, auxiliary attrs, and BPF socket storage. It can request a larger dump skb by increasing `cb->min_dump_alloc`.
- Bytecode filters are validated before dumps and interpreted by `inet_diag_bc_run()`. They support jumps, source/destination port comparisons, source/destination address prefix conditions, device, mark, cgroup, and auto-bound-port tests.
- Module init allocates the handler table, registers AF_INET and AF_INET6 sock_diag handlers, and registers the inet compatibility hook. Exit unregisters and frees the table.

## Dependencies

- Depends on netlink/sock_diag infrastructure, `linux/inet_diag.h`, TCP and INET common socket state, IPv6 address handling when enabled, BPF socket storage diagnostics, cgroup socket data, user namespace UID munging, netlink capability checks, and protocol-specific diagnostic handlers.
- Uses RCU and module reference counting to keep protocol handlers stable while dump/exact operations run.

## Integration Points

- Protocols such as TCP register their diagnostic implementation with `inet_diag_register()` using their IP protocol number.
- `sock_diag_register()` exposes AF_INET and AF_INET6 command handlers to userspace tools such as `ss`.
- `inet_sk_diag_fill()` is a shared formatter used by protocol dump implementations for established/listen sockets.
- Bytecode filtering is called by protocol dump walkers through `inet_diag_bc_sk()` for full sockets, request sockets, and timewait sockets.
- `SOCK_DESTROY` support is delegated to protocol handlers that provide `destroy`.

## Risks

- Netlink attribute sizing is error-prone. `inet_sk_diag_fill()` intentionally keeps BPF storage at the end so it can retry or send best-effort partial data for the first message.
- Bytecode validation must reject malformed jumps, short operands, unsupported families, and privileged mark filters; otherwise filter execution could read out of bounds or leak restricted fields.
- Handler lookup is RCU-protected but also module-pinned. Any register/unregister misuse can race with dumps or exact lookups.
- Compatibility paths translate old `inet_diag_req`/`TCPDIAG_GETSOCK` requests and can diverge from v2 behavior if extended attributes are mishandled.

## Test/Build Signals

- Build coverage should include `CONFIG_INET_DIAG`, optional `CONFIG_IPV6`, `CONFIG_SOCK_CGROUP_DATA`, `CONFIG_CGROUP_NET_CLASSID`, and BPF socket storage support.
- Runtime validation includes `ss -tuna`, filtered socket dumps by address/port/device/mark/cgroup, exact lookup, socket destroy, legacy TCPDIAG requests, and large BPF storage payload dumps that require `min_dump_alloc` expansion.
- Negative tests should cover malformed bytecode lengths/jumps, insufficient capabilities for mark filters, unknown protocols, and handler module unload/register conflicts.
