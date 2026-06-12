# Research: sources/linux/net/xdp/xdp_umem.h

## Purpose

`xdp_umem.h` declares the small internal UMEM API used by AF_XDP socket and buffer-pool code.

## Important APIs/Data Structures

- `xdp_get_umem(struct xdp_umem *umem)` increments UMEM references.
- `xdp_put_umem(struct xdp_umem *umem, bool defer_cleanup)` releases a reference and optionally defers cleanup.
- `xdp_umem_create(struct xdp_umem_reg *mr)` validates and creates a UMEM from user registration parameters.

## Control Flow

The header has no executable control flow. It lets `xsk.c` create/share/drop UMEMs and lets pool teardown release the backing memory.

## Dependencies

It includes `net/xdp_sock_drv.h` for `struct xdp_umem` and related driver-facing types.

## Integration Points

`xsk.c` includes this header for setsockopt, bind, release, and destruct paths. `xsk_buff_pool.c` includes it to release UMEMs when pools are freed.

## Risks

The API exposes only refcount and create operations, so callers must already understand ownership rules. Passing the wrong `defer_cleanup` value can move expensive cleanup into an unsafe context or delay resource release unnecessarily.

## Test/Build Signals

Build signals are successful inclusion by `xsk.c`, `xdp_umem.c`, and `xsk_buff_pool.c`. Runtime signals come from UMEM registration, shared UMEM reference counts, and close-path cleanup behavior.
