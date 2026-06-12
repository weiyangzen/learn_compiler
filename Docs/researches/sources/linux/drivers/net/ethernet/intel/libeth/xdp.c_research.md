# Research: sources/linux/drivers/net/ethernet/intel/libeth/xdp.c

## Purpose
`libeth/xdp.c` implements common libeth XDP infrastructure: shared XDPSQ locking, cleanup timer initialization, XDP Tx bulk exception handling, `.ndo_xdp_xmit` return cleanup, XDP buffer stash/save/restore, fragment attachment, XDP program exception handling, bulk buffer return, queue threshold calculation, netdev XDP feature setup, and module attach/detach to base libeth.

## Important APIs/Data Structures
- Exports: `libeth_xdpsq_share`, `__libeth_xdpsq_get/put/lock/unlock()`, `libeth_xdpsq_init_timer()`, `libeth_xdp_tx_exception()`, `libeth_xdp_xmit_return_bulk()`, `libeth_xdp_load_stash()`, `libeth_xdp_save_stash()`, `__libeth_xdp_return_stash()`, `libeth_xdp_return_buff_slow()`, `libeth_xdp_buff_add_frag()`, `libeth_xdp_prog_exception()`, `libeth_xdp_return_buff_bulk()`, `libeth_xdp_queue_threshold()`, `__libeth_xdp_set_features()`, and `libeth_xdp_set_redirect()`.
- Important structures include `struct libeth_xdpsq_lock`, `struct libeth_xdpsq_timer`, `struct libeth_xdp_tx_bulk`, `struct libeth_xdp_tx_frame`, `struct libeth_xdp_buff`, and `struct libeth_xdp_buff_stash`.
- Module-local `xdp_ops` provides base-libeth attach callbacks.

## Control Flow
XDPSQ sharing increments/decrements a static key and initializes a spinlock when queues must be shared. Tx exception handling either shifts unsent frames back to the front of the bulk for retry or drops/returns remaining frames through XSk, native XDP, or ndo-xmit cleanup. Buffer stash helpers convert between on-stack XDP buffers and saved queue state for multi-buffer/incomplete frames. Fragment attach recycles both head and fragment on failure. Program exceptions warn/trace invalid or failed verdicts and dispatch XSk-specific exception cleanup when the memory type is XSK. Module init attaches XDP callbacks to base libeth; module exit detaches them.

## Dependencies
- Includes `<net/libeth/xdp.h>` and private `priv.h`.
- Depends on XDP core, BPF/XDP tracing, netmem/page-pool recycling, skb shared info, static keys, spinlocks, delayed work, DMA unmap helpers, and netdevice XDP feature APIs.
- Imports the `LIBETH` namespace and exports `LIBETH_XDP` symbols.

## Integration Points
- Base `tx.c` uses attached callbacks to complete XDP SQEs.
- `xsk.c` supplies XSk-specific slowpaths called from XDP exception and feature setup paths.
- Drivers using libeth_xdp can advertise XDP features, manage XDP Tx queues, process multi-buffer Rx, and handle XDP_TX/REDIRECT cleanup through these helpers.

## Risks
- Tx bulk exception semantics are subtle: retry versus drop is controlled by flags, and wrong handling can leak frames or double-free DMA mappings.
- Shared XDPSQ mode warns of possible slowdown and must correctly balance static key get/put calls.
- Stash save/load must preserve headroom, frame size, and flags for incomplete multi-buffer packets.
- Feature advertisement must match actual driver queue/pool capabilities, especially XSK zerocopy segment limits.

## Test/Build Signals
- Build should produce `libeth_xdp.o` with `MODULE_IMPORT_NS("LIBETH")`.
- Runtime signals include successful module attach/detach, XDP program attach, XDP_TX/REDIRECT/drop paths without leaks, correct feature flags in `ethtool -k`/netdev XDP feature reporting, and XDPSQ sharing notices when applicable.
