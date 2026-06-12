# Research: sources/linux/tools/lib/bpf/netlink.c

## Purpose
`netlink.c` implements libbpf's netlink-backed XDP and TC public APIs. It opens netlink sockets, sends route/generic netlink requests, parses responses, and translates public option structs into kernel netlink attributes.

## Important APIs/Data Structures
- Public XDP APIs: `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, and `bpf_xdp_query_id`.
- Public TC APIs: `bpf_tc_hook_create`, `bpf_tc_hook_destroy`, `bpf_tc_attach`, `bpf_tc_detach`, and `bpf_tc_query`.
- `struct xdp_link_info` stores aggregate XDP attach mode and program IDs.
- `struct xdp_id_md` carries requested interface/flags plus filled XDP info and feature flags.
- `struct xdp_features_md` carries generic-netlink netdev feature query results.
- `struct bpf_cb_ctx` carries TC option output and a processed flag through netlink callbacks.
- Callback typedefs `libbpf_dump_nlmsg_t` and `__dump_nlmsg_t` separate message-level parsing from attribute-level callbacks.
- `struct libbpf_nla_req` and helpers from `nlattr.h` are used to build bounded netlink requests.

## Control Flow
Socket flow starts in `libbpf_netlink_send_recv`: open a netlink socket with extended ACK enabled when possible, set sequence and pid fields, send the prepared request, receive one or more responses, validate pid/sequence, handle `NLMSG_ERROR` and `NLMSG_DONE`, and dispatch parser callbacks. XDP attach builds an `RTM_SETLINK` request with nested `IFLA_XDP` attributes for FD, flags, and optional expected FD. XDP query dumps links through `RTM_GETLINK`, parses `IFLA_XDP` nested attributes, then optionally resolves the `netdev` generic-netlink family and queries device XDP features. TC hook creation/destroy modifies qdiscs. TC attach builds an `RTM_NEWTFILTER` BPF filter request, adds BPF FD/name/flags attributes, requests echo, and parses returned handle/priority/program ID. TC detach and query build delete/get filter requests and reuse the common parser.

## Dependencies
The file depends on socket, time, memory, and network byte-order libc APIs; Linux `bpf.h`, `if_ether.h`, `pkt_cls.h`, `rtnetlink.h`, and `netdev.h`; public `bpf.h` syscall wrappers; public `libbpf.h`; `libbpf_internal.h`; and `nlattr.h`.

## Integration Points
The implemented declarations are exposed in `libbpf.h`. Attribute parsing and request construction are delegated to `nlattr.c`/`nlattr.h`. `bpf_prog_get_info_by_fd` supplies TC program names and IDs. The code integrates with kernel route netlink for XDP and TC and generic netlink for optional netdev XDP feature reporting.

## Risks
Netlink is asynchronous and multipart, so pid/sequence validation and buffer resizing are critical. Extended ACK support is optional, and request failures may depend on kernel version and privileges. The fixed-size `libbpf_nla_req` buffer can return `-EMSGSIZE` if attributes grow. XDP flags must specify at most one mode. TC attach validates handle/priority/replace flags tightly; incorrect parent mapping can detach or query the wrong filter. The generic-netlink family resolution path treats missing `netdev` support specially, but other errors propagate.

## Test/Build Signals
Build signals include availability of route and netdev UAPI constants. Runtime tests should cover netlink response pid/sequence mismatch handling, extended ACK logging, XDP attach/detach/query on valid and invalid interfaces, feature query with and without `netdev` generic-netlink support, TC qdisc create/delete, TC attach/query/detach with echo parsing, invalid option sizes, invalid flags, and small request buffer overflow paths.
