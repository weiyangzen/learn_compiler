# Research: sources/linux/include/linux/inet_diag.h

## Purpose
Defines the in-kernel interface for INET socket diagnostic handlers and dump helpers.

## Important APIs/Data Structures
`struct inet_diag_handler` provides dump, destroy, bytecode filtering, and idiag_get_info hooks. `struct inet_diag_dump_data` stores request nlattrs and bytecode references. Helpers fill diagnostic messages, compute attribute size, evaluate bytecode filters, and register/unregister handlers.

Structures: `struct inet_hashinfo`, `struct inet_diag_handler`, `struct bpf_sk_storage_diag`, `struct inet_diag_dump_data`, `struct inet_connection_sock`.
Representative macros/constants: `_INET_DIAG_H_`, `inet_diag_nla_bc`, `inet_diag_nla_bpf_stgs`.
Representative prototypes/inlines: `int inet_diag_bc_sk(const struct inet_diag_dump_data *cb_data, struct sock *sk);`; `void inet_diag_msg_common_fill(struct inet_diag_msg *r, struct sock *sk);`; `extern int inet_diag_register(const struct inet_diag_handler *handler);`; `extern void inet_diag_unregister(const struct inet_diag_handler *handler);`.

## Control Flow
A netlink diagnostic request selects a protocol handler; dump helpers walk sockets, filter with bytecode/BPF storage attributes, fill `inet_diag_msg`, and append protocol-specific data.

## Dependencies
- Direct includes: `net/netlink.h`, `uapi/linux/inet_diag.h`.
- Configuration gates observed: `CONFIG_IPV6`, `CONFIG_SOCK_CGROUP_DATA`.

## Integration Points
Connects protocol socket tables, netlink diag UAPI, BPF socket storage diagnostics, and `struct sock`/`inet_connection_sock` state.

## Risks
Handlers must respect netlink buffer sizing and socket locking. Attribute-size changes affect dump truncation and userspace compatibility.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
