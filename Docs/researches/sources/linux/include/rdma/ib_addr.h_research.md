# Research: sources/linux/include/rdma/ib_addr.h

## Purpose
`ib_addr.h` defines RDMA address resolution state and helper conversions between IP, GID, MAC, VLAN, and RDMA device addressing. It supports InfiniBand, iWARP, and RoCE-specific address handling.

## Important APIs/Data Structures
- `struct rdma_dev_addr` stores source/destination hardware addresses, broadcast data, device type, bound interface, transport, network namespace, selected SGID attribute, network type, and hop limit.
- Active APIs include `rdma_translate_ip()`, `rdma_resolve_ip()`, `rdma_addr_cancel()`, and address-size helpers.
- Inline helpers manipulate P_Key and MGID fields, convert IP to/from GID, read/write SGID and DGID, derive IBoE MTU, detect link-local and multicast addresses, build multicast MACs, parse VLAN IDs, and unwrap VLAN devices.

## Control Flow
Callers initialize `rdma_dev_addr`, including its network namespace, then either translate a local IP synchronously or resolve source/destination addresses asynchronously with a callback. Inline conversion helpers are used before and after resolution to populate path, AH, or CM data.

## Dependencies
The header depends on Linux networking headers, IPv4/IPv6 helpers, VLAN helpers, net namespaces, `rdma/ib_verbs.h`, and `rdma/ib_pack.h` for IB header-size constants and MTU helpers.

## Integration Points
It integrates RDMA CM and SA path logic with the kernel network stack. RoCE paths use IP-derived GIDs and Ethernet/VLAN helpers, while IB and iWARP use direct SGID/DGID accessors.

## Risks
`rdma_dev_addr->net` must be initialized before translation or resolution. GID offsets differ for ARPHRD_INFINIBAND versus Ethernet-like devices. RoCE GIDs are derived from IP addresses, so using `rdma_addr_get_sgid()`/`dgid()` for RoCE would be conceptually wrong. MTU calculation subtracts RDMA headers and can return 0 for undersized links.

## Test/Build Signals
Compile with RDMA core and networking configs. Runtime signals include successful address resolution callbacks, cancellation behavior, IPv4-mapped and IPv6 GID conversions, VLAN device handling, and valid RoCE MTU selection.
