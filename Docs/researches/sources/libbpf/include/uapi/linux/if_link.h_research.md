# Research: sources/libbpf/include/uapi/linux/if_link.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/if_link.h`
Purpose: very large rtnetlink UAPI for network link/device configuration, stats, nested link-type attributes, and XDP/link offload metadata. It is the main schema header for link-related netlink messages that libbpf and adjacent networking tools may consume.

Important symbols/configuration: `rtnl_link_stats`, `rtnl_link_stats64`, `rtnl_hw_stats64`, `rtnl_link_ifmap`, top-level `IFLA_*` enum, address-family nests (`IFLA_INET_*`, `IFLA_INET6_*`), and many subsystem-specific nested attribute enums for bridge, bridge port, VLAN, MACVLAN, VXLAN, GENEVE, bonding, SR-IOV, XDP, tun, rmnet, etc. XDP integration points include `XDP_FLAGS_*`, `XDP_ATTACHED_*`, and `IFLA_XDP_*`.

Dependencies/integration: includes `<linux/types.h>` and `<linux/netlink.h>`. The header defines netlink attribute IDs and fixed structs that are serialized over rtnetlink, so parsers/builders must respect numeric ordering and nested layouts.

Risks/study notes: this is ABI-heavy and append-only in practice; enum ordering and struct field layout must remain stable. Many comments specify read-only attributes, units, defaults, or special nesting, which are essential for correct tooling. Study it as a schema catalog rather than an algorithmic implementation.
