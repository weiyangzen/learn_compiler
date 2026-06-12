# Research: sources/linux/tools/bpf/bpftool/netlink_dumper.c

## Purpose
`netlink_dumper.c` formats netlink attributes for BPF network attachments. It is the focused dumper used by `bpftool net` for XDP program IDs and classic TC BPF filters/actions.

## Important APIs/Data Structures
Important functions are `do_xdp_dump()` and `do_filter_dump()`. Internal helpers parse nested `IFLA_XDP`, `TCA_BPF_*`, and `TCA_ACT_*` attributes with `libbpf_nla_parse_nested()`. Formatting is abstracted through `NET_*` macros from `netlink_dumper.h`, so the same logic supports JSON and plain text.

## Control Flow
`do_xdp_dump()` checks for `IFLA_XDP`, parses attachment mode, emits device name and ifindex, then prints either a single program ID or the multi-attachment generic/driver/offload program IDs. `do_filter_dump()` checks that a TC filter kind is `bpf`, emits device and filter context, then delegates to `do_bpf_filter_dump()`, which prints filter name, ID, and BPF actions.

## Dependencies
The file depends on libbpf netlink attribute helpers, Linux rtnetlink and `tc_bpf` UAPI definitions, bpftool `main.h`, and `netlink_dumper.h`.

## Integration Points
`net.c` invokes these functions from netlink callbacks after it has opened sockets, requested link/class/qdisc/filter dumps, and provided device context. This file deliberately does not own socket I/O or command parsing.

## Risks
Malformed or unexpected nested attributes return `LIBBPF_ERRNO__NLPARSE`. The dumper assumes `TCA_KIND` is present when comparing kind strings in `do_filter_dump()`, so callers must provide well-formed TC messages. Any output macro change can affect both JSON and plain output.

## Test/Build Signals
It builds as part of bpftool. Runtime signals are visible through `bpftool net show` on systems with XDP and TC BPF filters, with both plain and JSON output needing comparison.
