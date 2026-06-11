# Research: sources/libbpf/src/netlink.c

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/netlink.c`
- Purpose: libbpf’s netlink-based implementation for XDP attach/query and TC qdisc/filter management.
- Important symbols/configuration: generic send/recv helpers (`libbpf_netlink_open`, `libbpf_netlink_send_recv`, `libbpf_netlink_recv`) handle socket setup, sequence/pid validation, multipart messages, and extended ACK parsing. Public APIs implemented here include `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, `bpf_xdp_query_id`, `bpf_tc_hook_create`, `bpf_tc_hook_destroy`, `bpf_tc_attach`, `bpf_tc_detach`, and `bpf_tc_query`.
- XDP role: attachment uses `RTM_SETLINK` with nested `IFLA_XDP` attributes and optional replace semantics. Querying first dumps `RTM_GETLINK` state, then optionally resolves generic-netlink family `"netdev"` to fetch feature flags and zero-copy segment limits.
- TC role: qdisc helpers configure either built-in `clsact` ingress/egress or custom qdisc mode. Filter attach/query/detach use `RTM_NEWTFILTER`, `RTM_GETTFILTER`, and `RTM_DELTFILTER` with `TCA_BPF_*` attributes; `tc_add_fd_and_name()` queries program info to synthesize a display name.
- Dependencies/integration: built on `nlattr.h` helpers, public `bpf.h` syscall wrappers, and internal logging/error utilities. It depends on many Linux routing/genetlink UAPIs.
- Risks: netlink message construction is manual and buffer-bounded by `struct libbpf_nla_req::buf[128]`, so attribute growth can hit `-EMSGSIZE`. Query paths rely on exact kernel attribute layouts and family availability. TC APIs validate option combinations strictly; caller misuse is rejected early.
- Study notes: the internal pattern is reusable: build `libbpf_nla_req`, add nested attrs with `nlattr_*`, send, then parse with `libbpf_nla_parse` helpers.
