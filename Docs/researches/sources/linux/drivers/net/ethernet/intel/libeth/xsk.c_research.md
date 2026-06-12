# Research: sources/linux/drivers/net/ethernet/intel/libeth/xsk.c

## Purpose
`libeth/xsk.c` implements libeth AF_XDP/XSk support helpers. It frees XSk buffers, attaches fragments, updates fragment stats, handles non-redirect XDP verdict slowpaths, creates/destroys XSk fill-queue state, schedules NAPI wakeups for XSk, and maps/unmaps XSk pools for DMA.

## Important APIs/Data Structures
- Exports: `libeth_xsk_buff_free_slow()`, `libeth_xsk_buff_add_frag()`, `libeth_xsk_buff_stats_frags()`, `__libeth_xsk_run_prog_slow()`, `libeth_xskfq_create()`, `libeth_xskfq_destroy()`, `libeth_xsk_init_wakeup()`, `libeth_xsk_wakeup()`, and `libeth_xsk_setup_pool()`.
- Internal helpers: `libeth_xsk_tx_return_bulk()` and `libeth_xsk_prog_exception()`.
- Metadata ops: `libeth_xsktmo_slow` with `.tmo_request_checksum = libeth_xsktmo_req_csum`.
- Structures include `struct libeth_xdp_buff`, `struct libeth_xskfq`, `struct libeth_rq_napi_stats`, `call_single_data_t`, and XSk pool/buff types.

## Control Flow
XDP_TX bulk return iterates unsent frames and frees their XSk buffers. Fragment attach calls `xsk_buff_add_frag()` and frees both head and frag on failure. The XSk XDP slowpath handles `DROP`, `TX`, and `PASS` directly, while unusual actions or redirect errors go to libeth XDP exception handling. Fill-queue creation allocates FQEs, initializes pending count, refill threshold, frame size, and frag step; destroy clears queue sizing fields and frees FQEs. Wakeup initialization stores a NAPI scheduling callback in a CSD, and wakeup either marks scheduled NAPI missed, sends an async call to the target CPU, or schedules locally. Pool setup maps or unmaps the XSk pool with weak-ordering/skip-sync DMA attributes.

## Dependencies
- Includes `<net/libeth/xsk.h>` and private `priv.h`.
- Depends on AF_XDP core APIs, XDP buffer helpers, NAPI scheduling, SMP call-single data, DMA mapping, and libeth_xdp helpers.

## Integration Points
- `xdp.c` delegates XSk exceptions and feature metadata references here.
- Drivers with XSk zerocopy queues use the fill-queue create/destroy, wakeup, and pool setup helpers.
- Base libeth Tx completion can free XSk buffers through the attached XDP ops path.

## Risks
- XSk pool DMA mapping must match queue enable/disable lifetime; leaks or stale mappings would affect userspace buffers.
- Wakeup CPU selection normalizes out-of-range queue IDs but still depends on CPU online state.
- `XDP_REDIRECT` with `-ENOBUFS` can return `LIBETH_XDP_ABORTED` when need-wakeup queues run out of buffers; drivers must honor that polling signal.
- Fragment attach failure frees both buffers, so callers must not reuse either pointer after a `NULL` result.

## Test/Build Signals
- Compile validates `LIBETH_XDP` exports and AF_XDP API use.
- Runtime signals include successful XSk socket bind/wakeup, DMA pool map/unmap, fill queue refill thresholds, multi-buffer XSk traffic, and correct behavior for XDP_DROP/PASS/TX/REDIRECT errors.
