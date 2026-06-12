# Research: sources/linux/tools/bpf/bpftool/net.c

## Purpose
`net.c` implements the `bpftool net` subcommand. It lists network-facing BPF attachments and attaches or detaches programs for XDP and TCX attach points. Its show path covers XDP, classic TC filters/actions, TCX/netkit query results, flow dissector attachment, and netfilter BPF links.

## Important APIs/Data Structures
Key local structures are `ip_devname_ifindex`, `bpf_netdev_t`, `bpf_tcinfo_t`, `bpf_filter_t`, and `bpf_attach_info`. `enum net_attach_type` maps CLI strings such as `xdp`, `xdpdrv`, `tcx_ingress`, and `tcx_egress` to behavior. Important external APIs include route netlink sockets, `libbpf_nla_parse()`, `bpf_xdp_attach()`, `bpf_prog_attach[_opts]()`, `bpf_prog_detach()`, `bpf_prog_query[_opts]()`, and BPF link enumeration helpers.

## Control Flow
`do_net()` dispatches to `show`, `attach`, `detach`, or `help`. Show opens a `NETLINK_ROUTE` socket, dumps links to collect devices and XDP state, walks TC class/qdisc/filter handles, queries TCX/netkit attachments directly with `bpf_prog_query_opts()`, checks `/proc/self/ns/net` for a flow dissector, then enumerates netfilter links. Attach parses an attach type, program fd, device name, and optional `overwrite` or `prepend`; detach parses type and device and calls the matching XDP or TCX helper.

## Dependencies
The file depends on libbpf, Linux rtnetlink and TC UAPI headers, bpftool `main.h`, `bpf/nlattr.h`, and `netlink_dumper.h`. It calls dumper helpers from `netlink_dumper.c` and generic bpftool helpers such as `prog_parse_fd()`, `cmd_select()`, and JSON writer globals.

## Integration Points
This is the top-level CLI integration for network BPF state. It integrates legacy netlink-discovered TC filters with newer BPF query APIs and BPF link enumeration so one command can present mixed attachment models.

## Risks
Netlink parsing must reject bad sequence or pid values and malformed attributes. Attachment semantics differ by type: `overwrite` is XDP-only and `prepend` is TCX-only. `show_dev_tc_bpf()` calls `BPF_TCX_EGRESS` twice, which looks suspicious and should be checked against expected output. Output shape must remain compatible for plain and JSON modes.

## Test/Build Signals
Build coverage comes through the bpftool build with libbpf and route netlink headers available. Runtime validation needs privileged kernels with XDP, TC/TCX, flow dissector, and netfilter BPF link support; older kernels may silently omit unsupported sections.
