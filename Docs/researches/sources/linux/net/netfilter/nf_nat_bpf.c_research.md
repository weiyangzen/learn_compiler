# Research: sources/linux/net/netfilter/nf_nat_bpf.c

## Purpose
`nf_nat_bpf.c` exposes an unstable BPF kfunc that lets XDP and TC-BPF programs set NAT information on newly allocated conntrack entries before insertion.

## Important APIs/data structures
- `bpf_ct_set_nat_info()` is the BPF-visible kfunc.
- `struct nf_nat_range2` is built from the supplied address, optional port, and manipulation type.
- `nf_bpf_nat_kfunc_set` lists the kfunc for BTF registration.
- `register_nf_nat_bpf()` registers the kfunc set for `BPF_PROG_TYPE_XDP` and `BPF_PROG_TYPE_SCHED_CLS`.

## Control flow
The kfunc casts `nf_conn___init` to the real conntrack object, validates IPv4 or IPv6 family, initializes an address-mapping NAT range, optionally adds a fixed protocol port if `port > 0`, and calls `nf_nat_setup_info()`. It maps an `NF_DROP` setup result to `-ENOMEM` and success to zero. Registration first installs the set for XDP, then for TC.

## Dependencies
The file depends on BPF kfunc/BTF ID infrastructure, conntrack BPF allocation types, conntrack core helpers, and NAT setup from `nf_nat_core.c`.

## Integration points
`nf_nat_core.c` calls `register_nf_nat_bpf()` during NAT module init. BPF programs that allocate conntracks through supported helpers can invoke this kfunc before committing the entry.

## Risks
The interface is explicitly unstable and only valid for referenced init-state conntracks. The helper only validates L3 family, so misuse of manipulation type or port semantics relies on downstream NAT checks. If XDP registration succeeds but TC registration fails, the function returns failure without local rollback in this file.

## Test/build signals
Build coverage requires BPF kfunc, BTF, conntrack BPF, and NAT. Runtime tests should load XDP and TC programs using the kfunc for IPv4 and IPv6, verify fixed and random-port behavior, and check rejection for unsupported families.
