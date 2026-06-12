# Research: sources/linux/net/xdp/xskmap.c

## Purpose

`xskmap.c` implements the BPF `BPF_MAP_TYPE_XSKMAP` used by XDP programs to redirect packets into AF_XDP sockets.

## Important APIs/Data Structures

- `struct xsk_map` stores an array of RCU-protected `xdp_sock` pointers.
- `struct xsk_map_node` tracks reverse membership from socket to map entry.
- `xsk_map_ops` provides BPF map allocation, lookup, update, delete, redirect, memory usage, BTF, and JIT lookup generation callbacks.
- `xsk_map_try_sock_delete()` removes a socket from a map entry during socket release.

## Control Flow

Map allocation validates key/value sizes, flags, and entry count, then allocates the map array. Updates look up a PF_XDP socket fd, require an RX ring, allocate a reverse-membership node, enforce `BPF_NOEXIST`/`BPF_EXIST`, add the node to the socket map list, and RCU-publish the socket pointer. Deletes clear the map entry with RCU semantics and remove reverse membership. Redirect calls `__bpf_xdp_redirect_map()` with the XSKMAP lookup callback. Socket release repeatedly asks maps to delete entries referencing the socket.

## Dependencies

The file depends on BPF map infrastructure, socket fd lookup, PF_XDP socket layout, RCU, spinlocks, BTF IDs, and redirect helpers implemented by the XDP/BPF core.

## Integration Points

User space updates XSKMAP entries with AF_XDP socket fds. XDP programs redirect packets through `bpf_redirect_map()`, which uses this map's redirect operation. `xsk.c` uses reverse membership lists to remove sockets from all maps during release.

## Risks

Map and socket locks have an explicit ordering to avoid deadlocks. Updates must not publish sockets without RX rings. RCU lifetime protects XDP/NAPI lookups while map updates and socket releases proceed. Memory usage includes reverse nodes, so leaks would keep map references alive.

## Test/Build Signals

Tests should cover invalid map attributes, update/delete flags, rejection of non-PF_XDP fds or sockets without RX rings, redirect lookup bounds, socket release cleanup from maps, BPF verifier/JIT lookup generation, and memory usage accounting.
