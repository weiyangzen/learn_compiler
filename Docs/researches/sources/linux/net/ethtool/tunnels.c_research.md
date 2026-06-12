# Research: sources/linux/net/ethtool/tunnels.c

## Purpose
Implements ethtool netlink retrieval and dump of UDP tunnel offload tables advertised by a net device.

## Important APIs/Data Structures
- `ethnl_tunnel_info_get_policy` validates the request header.
- `udp_tunnel_nic_info` and its `tables[]` describe supported tunnel types and table sizes.
- `struct ethnl_tunnel_info_dump_ctx` tracks request info and dump ifindex.
- Static assertions ensure ethtool tunnel type ids match `ilog2()` of kernel UDP tunnel type bits.

## Control Flow
Single-device GET parses and pins a device, enters RTNL, computes reply size from the device's tunnel table metadata and any static IANA VXLAN entry, initializes an ethtool reply, fills nested UDP port table data, and replies. DUMP iterates netdevs under RTNL, emits a reply header, attempts to fill tunnel info, skips devices returning `-EOPNOTSUPP`, and handles partial skb fullness with the usual dump convention.

`ethnl_tunnel_info_fill_reply()` creates `_TUNNEL_INFO_UDP_PORTS`, then one nested table per populated hardware table, adding table size, supported type bitset, and entries from `udp_tunnel_nic_dump_write()`. If the device advertises static IANA VXLAN, it appends a synthetic one-entry table.

## Dependencies
- `net/udp_tunnel.h` and `net/vxlan.h`.
- Etthool bitset helpers and generic reply/dump helpers.
- Device field `dev->udp_tunnel_nic_info`.
- UDP tunnel dump helpers `udp_tunnel_nic_dump_size()` and `udp_tunnel_nic_dump_write()`.

## Integration Points
- Used by ethtool netlink tunnel-info commands rather than `ethnl_request_ops`.
- Exposes hardware offload table contents and static VXLAN offload assumptions to userspace.

## Risks
- The fill path assumes table metadata remains stable under RTNL.
- Devices with no tunnel info return `-EOPNOTSUPP`; dump code intentionally skips them, while direct GET reports extack.
- Synthetic static VXLAN table must stay consistent with userspace type encoding.

## Test/Build Signals
- Static assertions catch mismatch between UDP tunnel type bit positions and ethtool uapi ids.
- No file-local tests are present.
