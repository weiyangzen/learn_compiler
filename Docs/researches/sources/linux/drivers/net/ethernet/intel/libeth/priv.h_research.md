# Research: sources/linux/drivers/net/ethernet/intel/libeth/priv.h

## Purpose
`priv.h` is the private cross-object header for libeth and libeth_xdp. It declares internal XDP/XSk callbacks and the attach/detach mechanism used to connect optional XDP support to the base libeth module.

## Important APIs/Data Structures
- Forward declarations for `struct libeth_xdp_buff`, `struct libeth_xdp_tx_frame`, `struct skb_shared_info`, `struct xdp_frame_bulk`, and `enum xdp_action`.
- `extern const struct xsk_tx_metadata_ops libeth_xsktmo_slow`.
- Internal helpers: `libeth_xsk_tx_return_bulk()` and `libeth_xsk_prog_exception()`.
- `struct libeth_xdp_ops` with `bulk` and `xsk` callbacks.
- `libeth_attach_xdp()` plus inline `libeth_detach_xdp()`.

## Control Flow
The base library calls `libeth_attach_xdp()` to update static calls with XDP/XSk implementations. The XDP module calls attach during module init and detach during module exit. When detached, base Tx completion has null static calls and skips XDP-only completion handling.

## Dependencies
- Includes only `<linux/types.h>` directly and relies on forward declarations to keep private coupling light.
- Implemented by `tx.c`, `xdp.c`, and `xsk.c`.

## Integration Points
- `tx.c` defines `libeth_attach_xdp()` and static-call slots.
- `xdp.c` provides `struct libeth_xdp_ops xdp_ops` and calls attach/detach.
- `xsk.c` provides XSk slowpath helpers declared here.

## Risks
- Callback signatures must stay aligned with static-call definitions in `tx.c`.
- The attach/detach path crosses module boundaries; stale callbacks on unload would be severe, so `libeth_detach_xdp()` must run on XDP module exit.
- This header is private and should not become a driver-facing API without namespace and lifetime review.

## Test/Build Signals
- Compile validates cross-object prototypes.
- Runtime/module signals include successful `libeth_xdp` load attaching callbacks, unload detaching callbacks, and Tx completion of XDP buffers only when XDP support is present.
