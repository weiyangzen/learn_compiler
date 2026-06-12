# Research: sources/linux/include/uapi/linux/packet_diag.h

## Purpose
This header defines the netlink diagnostic ABI for AF_PACKET sockets. It lets userspace request and receive packet socket metadata, multicast lists, ring configuration, fanout, memory info, and filters.

## Important APIs/Data Structures
`struct packet_diag_req` is the request structure with family, protocol, inode, show mask, and cookie. `PACKET_SHOW_*` bits select classes of information. `struct packet_diag_msg` identifies response sockets. Attribute IDs include info, multicast list, RX/TX rings, fanout, UID, memory info, and filter. `struct packet_diag_info`, `struct packet_diag_mclist`, and `struct packet_diag_ring` describe socket options, multicast memberships, and ring layout.

## Control Flow
Userspace sends a packet diag request with a `pdiag_show` mask. The kernel responds with `packet_diag_msg` records and selected netlink attributes. Consumers parse attributes according to the requested mask and attribute IDs.

## Dependencies
The header includes `<linux/types.h>` and relies on the broader socket diagnostic netlink framework for transport and message wrapping.

## Integration Points
This ABI integrates with diagnostics tools such as `ss`-style socket inspectors and AF_PACKET monitoring utilities. It complements packet socket options by making state discoverable through netlink.

## Risks
Consumers must check which attributes are present rather than assuming a show bit always yields data. `pdmc_addr` is fixed at 32 bytes, matching `MAX_ADDR_LEN`; address length must be interpreted via `pdmc_alen`. Cookies and inode filters must be handled carefully during socket churn.

## Test/Build Signals
Build checks verify struct and flag visibility. Runtime tests should create AF_PACKET sockets with rings, fanout, filters, and multicast memberships, then query with different `PACKET_SHOW_*` masks and validate returned attributes.
