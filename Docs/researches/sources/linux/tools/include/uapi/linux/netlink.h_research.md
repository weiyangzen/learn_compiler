# Research: sources/linux/tools/include/uapi/linux/netlink.h

## Purpose

`netlink.h` defines the core Linux netlink socket ABI: protocol numbers, socket address layout, message header layout, message flags, alignment helpers, error attributes, socket options, mmap ring structures, netlink attributes, and bitfield attribute payloads.

## Important APIs and Data Structures

Important structures include `sockaddr_nl`, `nlmsghdr`, `nlmsgerr`, `nl_pktinfo`, `nl_mmap_req`, `nl_mmap_hdr`, `nlattr`, and `nla_bitfield32`. Important macros include `NETLINK_*`, `NLM_F_*`, `NLMSG_ALIGN()`, `NLMSG_LENGTH()`, `NLMSG_SPACE()`, `NLMSG_DATA()`, `NLMSG_NEXT()`, `NLMSG_OK()`, `NLMSG_PAYLOAD()`, control message types, `NETLINK_*` socket options, `NLA_F_NESTED`, `NLA_F_NET_BYTEORDER`, `NLA_TYPE_MASK`, and `NLA_ALIGN()`.

## Control Flow

Userspace sends and receives `nlmsghdr` records over netlink sockets. Multipart dumps use `NLM_F_MULTI` and terminate with `NLMSG_DONE`; errors use `NLMSG_ERROR` and optional extended ack attributes. Payloads commonly contain aligned `nlattr` sequences.

## Dependencies

The header includes `<linux/kernel.h>`, `<linux/socket.h>`, and `<linux/types.h>` for alignment helpers, socket family types, and fixed-width fields.

## Integration Points

It is the foundation for rtnetlink, generic netlink, netfilter netlink, audit, uevent, and the link/address/neighbour headers in this group.

## Risks

Alignment is mandatory for safe traversal. `NLMSG_OK` and `NLMSG_NEXT` must be used with trusted remaining lengths. Attribute type flags share bits with the type value and must be masked with `NLA_TYPE_MASK`.

## Test and Build Signals

Signals include netlink message construction/parsing tests, multipart dump handling, extended ack parsing, mmap ring status transitions, and nested attribute traversal checks.
