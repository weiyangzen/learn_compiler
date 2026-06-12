# Research: sources/linux/include/linux/mroute6.h

## Purpose
`mroute6.h` declares IPv6 multicast routing interfaces, option dispatch helpers, and IPv6-specific multicast forwarding cache keys.

## Important APIs/Data Structures
It provides `ip6_mroute_opt()`, IPv6 multicast routing socket option declarations or stubs, input/output/init/cleanup hooks, ioctl handlers, multiple-table rule-default checks, `struct mfc6_cache_cmp_arg`, `struct mfc6_cache`, `MFC_ASSERT_THRESH`, `ip6mr_get_route()`, `mroute6_is_socket()`, `ip6mr_sk_done()`, and `ip6mr_sk_ioctl()`.

## Control Flow
With `CONFIG_IPV6_MROUTE`, IPv6 multicast socket options, packet input/output, ioctls, and socket teardown call the multicast routing implementation. Without it, most operations return protocol-not-supported or fall back to normal IPv6 output. The socket ioctl wrapper copies typed user buffers for MIF and source/group counters.

## Dependencies
It depends on PIM, skbuff queues, network namespaces, UAPI IPv6 multicast routing, common mroute structures, sockptr helpers, and fib rules.

## Integration Points
Used by IPv6 multicast forwarding, PIM6/MLD control sockets, fib rules for multiple tables, proc/netlink route reporting, and shared mroute infrastructure.

## Risks
Disabled stubs must preserve fallback IPv6 output behavior. `struct mfc6_cache` embeds `mr_mfc` first for common code casting. Userspace ioctl buffer sizes must match UAPI structures.

## Test/Build Signals
Build with IPv6 multicast routing and multiple-table variants. Runtime signals include MRT6 socket options, multicast packet forwarding, ioctl counters, route dumps, socket teardown, and non-mroute IPv6 output fallback.
