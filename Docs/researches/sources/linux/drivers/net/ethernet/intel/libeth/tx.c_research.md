# Research: sources/linux/drivers/net/ethernet/intel/libeth/tx.c

## Purpose
`libeth/tx.c` provides base Tx completion dispatch that can complete either normal libeth SQEs or optional XDP/XSk SQEs. It also owns the static-call attach point used by the XDP extension module.

## Important APIs/Data Structures
- Exported APIs: `libeth_tx_complete_any()` and `libeth_attach_xdp()`.
- Static calls: `DEFINE_STATIC_CALL_NULL(bulk, libeth_xdp_return_buff_bulk)` and `DEFINE_STATIC_CALL_NULL(xsk, libeth_xsk_buff_free_slow)`.
- Inputs include `struct libeth_sqe`, `struct libeth_cq_pp`, and XDP callbacks from `struct libeth_xdp_ops`.

## Control Flow
`libeth_tx_complete_any()` checks whether an SQE type is in the XDP range. Normal SQEs are passed to `libeth_tx_complete()`. XDP SQEs are passed to `__libeth_xdp_complete_tx()` with current static-call targets for bulk XDP return and XSk buffer free. `libeth_attach_xdp()` updates those static calls to the supplied callbacks or clears them when `ops` is `NULL`.

## Dependencies
- Includes `<net/libeth/xdp.h>` and private `priv.h`.
- Base completion depends on inline or external helpers from libeth public headers.
- XDP callback implementations live in `xdp.c` and `xsk.c`, but are optional at runtime through static-call null targets.

## Integration Points
- Base libeth queue teardown/completion paths can call this helper without knowing whether a queued SQE is normal or XDP.
- `libeth_xdp` module attaches callbacks during init and detaches on exit.
- The Makefile places this file in `libeth.o`, while XDP implementations live in `libeth_xdp.o`.

## Risks
- Type classification by `__LIBETH_SQE_XDP_START` must match all SQE type definitions.
- Static calls must be cleared before XDP module code is unloaded.
- If XDP callbacks are absent, XDP SQEs cannot be completed by the optional path; users must ensure module dependency/lifetime is correct.

## Test/Build Signals
- Compile validates static-call targets and symbol namespace export.
- Runtime signals include correct completion of normal SQEs with only `LIBETH`, and correct XDP/XSk cleanup after `LIBETH_XDP` attaches callbacks.
