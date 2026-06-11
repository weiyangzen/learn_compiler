# Research: sources/libbpf/include/uapi/linux/netlink.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/netlink.h`
Purpose: foundational netlink UAPI defining socket families, message headers, flags, alignment helpers, error reporting, mmap transport structs, generic attribute header format, and attribute policy metadata types.

Important symbols/configuration: `NETLINK_*` family numbers, `struct sockaddr_nl`, `struct nlmsghdr`, message flags `NLM_F_*`, helpers like `NLMSG_ALIGN`, `NLMSG_DATA`, `NLMSG_NEXT`, `NLMSG_OK`, control message types `NLMSG_ERROR/DONE`, `struct nlmsgerr`, `enum nlmsgerr_attrs`, `struct nlattr`, `NLA_F_*`, alignment macros, `struct nla_bitfield32`, and policy enums `netlink_attribute_type` and `netlink_policy_type_attr`.

Dependencies/integration: includes `<linux/const.h>`, `<linux/socket.h>`, and `<linux/types.h>`. This header underpins `if_link.h`, `netdev.h`, and any libbpf netlink helper code.

Risks/study notes: correctness depends on honoring alignment macros and nested/network-byte-order flags. The policy enums are introspection metadata, not actual attribute payload values; parsers must not conflate them.
