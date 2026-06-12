# Research: sources/linux/net/ipv6/xfrm6_tunnel.c

## Purpose
Implements the IPv6 XFRM tunnel type and per-network-namespace SPI allocator/lookup for IPv6 tunnel mode, plus module registration for IPv6 and IPv4-over-IPv6 tunnel receive handlers.

## Important APIs/Data Structures
- `struct xfrm6_tunnel_net` stores per-net SPI hash tables by address and by SPI plus the next allocation cursor.
- `struct xfrm6_tunnel_spi` stores source address, allocated SPI, refcount, RCU linkage, and hash nodes.
- `xfrm6_tunnel_spi_lookup()` and `xfrm6_tunnel_alloc_spi()` are exported SPI lookup/allocation APIs.
- `xfrm6_tunnel_type` registers the XFRM type for `IPPROTO_IPV6`.
- `xfrm6_tunnel_handler` and `xfrm46_tunnel_handler` receive tunnel packets for AF_INET6 and AF_INET registrations.
- `xfrm6_tunnel_net_ops` creates per-net SPI tables.

## Control Flow
Module init creates a slab cache, registers per-net state, registers the XFRM tunnel type, then registers IPv6 and IPv4 tunnel handlers with rollback on failure. SPI allocation takes the global tunnel SPI spinlock, reuses an existing address entry by incrementing its refcount or scans the SPI range for a free value, then inserts the allocation into both hash tables under RCU. Tunnel receive finds the SPI for the IPv6 source address and calls `xfrm6_rcv_spi()` with `IPPROTO_IPV6`. State initialization only accepts tunnel mode without additional encapsulation and sets the IPv6 header length. State destruction frees the SPI reference for the source address. Module exit deregisters handlers/type/per-net state, waits for RCU callbacks, and destroys the slab cache.

## Dependencies
Depends on generic XFRM type and tunnel handler registration, IPv6 address hashing/equality, RCU hlist management, per-net generic storage, ICMPv6 error types, and `xfrm6_rcv_spi()` from the IPv6 XFRM input path.

## Integration Points
Exports SPI allocation/lookup for other XFRM tunnel users. Registers `MODULE_ALIAS_XFRM_TYPE(AF_INET6, XFRM_PROTO_IPV6)` for module autoloading. The XFRM state lifecycle calls `init_state`, `input`, `output`, and `destructor` callbacks in `xfrm6_tunnel_type`.

## Risks
SPI allocation is global-lock protected but RCU-visible, so list insertion/removal, refcounts, and `rcu_barrier()` are correctness-critical. Per-net exit flushes XFRM state and warns if SPI tables are not empty, making leaks visible. The allocation scan can fail with SPI 0 if the namespace exhausts the range or slab allocation fails. Tunnel type rejects encapsulation; callers expecting UDP-encapsulated IPv6 tunnel mode will receive `-EINVAL`.

## Test/Build Signals
Build signal is the IPv6 XFRM tunnel module. Runtime signals include module load/unload, per-net namespace teardown, IPv6 tunnel-mode SA creation/destruction, SPI reuse by source address, inbound tunnel packet dispatch, and warning-free namespace/module cleanup.
