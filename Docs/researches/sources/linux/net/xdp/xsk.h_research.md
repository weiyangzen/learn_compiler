# Research: sources/linux/net/xdp/xsk.h

## Purpose

`xsk.h` is the internal AF_XDP header for legacy mmap offset structures, XSKMAP membership nodes, socket casting, and pool registration helper declarations.

## Important APIs/Data Structures

- `struct xdp_ring_offset_v1` and `struct xdp_mmap_offsets_v1` preserve the old mmap-offset ABI layout.
- `struct xsk_map_node` links an `xdp_sock` to each XSKMAP entry containing it.
- `xdp_sk()` casts `struct sock` to `struct xdp_sock`.
- Declarations expose map deletion and queue-id pool registration helpers.

## Control Flow

The header has no standalone runtime control flow. It provides shared types and inline casting for `xsk.c`, `xskmap.c`, `xsk_diag.c`, and pool code.

## Dependencies

It depends on XDP socket types, BPF map forward declarations, RCU pointer annotations, and netdevice declarations supplied by including translation units.

## Integration Points

`xsk.c` uses the v1 offset structures for backward-compatible getsockopt responses. `xskmap.c` uses `xsk_map_node` to maintain reverse map membership. Drivers and pool assignment paths use the declared queue-id registration helpers implemented in `xsk.c`.

## Risks

Because `xdp_sk()` is a raw cast, it is only valid for PF_XDP sockets allocated with `struct xdp_sock` as the protocol object. The v1 ABI structs must remain layout-compatible with older user-space expectations.

## Test/Build Signals

Build signals are successful inclusion across AF_XDP objects. Runtime signals are old `XDP_MMAP_OFFSETS` users receiving v1-compatible offsets and map cleanup correctly finding sockets through `xsk_map_node`.
