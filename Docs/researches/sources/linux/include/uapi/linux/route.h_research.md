# Research: sources/linux/include/uapi/linux/route.h

## Purpose
`route.h` defines the legacy IPv4 routing ioctl ABI centered on `struct rtentry`. It is used by older tools and compatibility paths for adding, deleting, or inspecting routes outside the richer rtnetlink interface.

## Important APIs/Data Structures
`struct rtentry` carries destination, gateway, netmask, flags, metric, device pointer, MTU/window/initial RTT values, and compatibility aliases such as `rt_mss` to `rt_mtu`. Route flags include `RTF_UP`, `RTF_GATEWAY`, `RTF_HOST`, `RTF_DYNAMIC`, `RTF_MODIFIED`, `RTF_MTU`/`RTF_MSS`, `RTF_WINDOW`, `RTF_IRTT`, and `RTF_REJECT`.

## Control Flow
The header has no executable flow. Userspace constructs `rtentry` records and passes them to socket ioctls such as route add/delete operations. Kernel routing code validates the socket address fields and flags, translates the legacy request into FIB state, and reports or applies route attributes.

## Dependencies
It depends on `linux/if.h` for interface names and socket address-related declarations, plus compiler annotations. It is semantically tied to IPv4 route management and predates netlink route attributes.

## Integration Points
Integration points are legacy `route`-style tools, libc-visible networking headers, kernel route ioctl handlers, and compatibility layers that translate old routing requests into modern networking state.

## Risks
`rtentry` contains a userspace pointer for the device name and mixes socket address storage with numeric metrics, so compat handling and pointer validation are sensitive. The ABI is limited compared with rtnetlink and cannot represent many modern route attributes, which can lead to lossy translation or inconsistent behavior across address families.

## Test/Build Signals
Signals include UAPI compile coverage, legacy route add/delete ioctl tests, compat 32-bit userspace tests on 64-bit kernels, and comparisons showing equivalent simple IPv4 routes appear correctly through rtnetlink dumps.

