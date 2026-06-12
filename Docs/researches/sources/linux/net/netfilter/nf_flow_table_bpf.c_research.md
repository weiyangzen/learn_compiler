# Research: sources/linux/net/netfilter/nf_flow_table_bpf.c

## Purpose
This file exposes an unstable BPF kfunc for XDP programs to look up netfilter flowtable entries by a `bpf_fib_lookup` tuple. It registers the kfunc set for `BPF_PROG_TYPE_XDP`.

## Important APIs/Data Structures
- `struct bpf_flowtable_opts` currently contains an `error` out parameter.
- `bpf_xdp_flow_lookup()` is the exported BPF kfunc returning `struct flow_offload_tuple_rhash *` or NULL.
- `bpf_xdp_flow_tuple_lookup()` finds the flowtable for a device, looks up a tuple, and refreshes the flow.
- `nf_flow_register_bpf()` registers the BTF kfunc ID set.
- `nf_ft_kfunc_set` marks `bpf_xdp_flow_lookup` with `KF_RET_NULL`.

## Control Flow
The kfunc validates `opts_len` against `NF_BPF_FLOWTABLE_OPTS_SZ`. It builds a `struct flow_offload_tuple` from `bpf_fib_lookup` fields, branches on address family to fill IPv4 or IPv6 addresses and select Ethernet protocol, and rejects unsupported families. It looks up the receiving device's flowtable via the XDP rx queue device. Lookup failure writes a negative error code to `opts->error`; success refreshes the flow and returns the tuple hash.

## Dependencies
Dependencies include BPF/BTF kfunc registration, XDP context layout, netfilter flowtable lookup/refresh APIs, `bpf_fib_lookup` ABI fields, IPv4/IPv6 address structures, and module ownership for kfunc sets.

## Integration Points
Flowtable code calls `nf_flow_register_bpf()` to make the kfunc available to XDP programs. XDP BPF programs use the returned tuple hash as a flowtable lookup result, with compatibility explicitly documented as unstable.

## Risks
The interface is intentionally unstable. The cast from `xdp_md` to `xdp_buff` assumes kfunc context expectations. `opts` must be valid and sized exactly, or the function writes `-EINVAL`. Lookup is device-specific, so wrong `ifindex` or RX device association yields `-ENOENT`.

## Test/Build Signals
Build requires BPF, BTF, XDP, and flowtable support. Tests should cover kfunc registration, opts size validation, IPv4 and IPv6 tuple lookup, unsupported family errors, no-flowtable/no-entry errors, flow refresh on success, and verifier acceptance of XDP callers.
