# Research: sources/linux/include/net/gro_cells.h

## Purpose
Declares per-CPU GRO cell infrastructure for devices that defer receive processing into GRO-aware cells.

## Important APIs/Data Structures
`struct gro_cells` contains a per-CPU pointer to `struct gro_cell`. The API includes `gro_cells_receive()`, `gro_cells_init()`, and `gro_cells_destroy()`.

## Control Flow
Device code initializes cells for a net_device, submits received skbs with `gro_cells_receive()`, and destroys the per-CPU resources during teardown. Implementation details are outside this header.

## Dependencies
Depends on skb, slab, and netdevice definitions.

## Integration Points
Used by virtual or tunnel devices that need to feed skbs into GRO processing without implementing a full NAPI receive path directly.

## Risks
Per-CPU allocation and device teardown must be paired correctly. Since `struct gro_cell` is opaque here, callers should not assume storage layout or direct ownership.

## Test/Build Signals
Signals include successful device init/destroy paths, receive forwarding through GRO cells, and teardown without per-CPU leaks or use-after-free.
