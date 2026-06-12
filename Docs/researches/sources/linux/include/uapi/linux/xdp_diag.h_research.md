# Research: sources/linux/include/uapi/linux/xdp_diag.h

## Purpose
Defines the diagnostic netlink ABI for AF_XDP sockets and their rings, UMEM, memory, and statistics.

## Important APIs/data structures
Exports `struct xdp_diag_req`, `xdp_diag_msg`, show flags, attribute enum with `XDP_DIAG_MAX`, and payload structs for info, ring configuration, UMEM, and stats.

## Control flow
A diagnostic client requests AF_XDP sockets with selected show flags and receives messages plus optional attributes describing queues, rings, UMEM layout, zerocopy flags, memory info, and counters.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by AF_XDP observability tools, sock_diag netlink handlers, high-performance packet processing diagnostics, and debugging utilities.

## Risks
Ring and UMEM fields expose low-level queue layout; mismatches can misdiagnose packet loss or zerocopy state. Attribute range must remain stable.

## Test/build signals
Signals include diag dumps while AF_XDP sockets are active, show-flag coverage, ring/UMEM attribute parsing, and counter sanity under traffic.
