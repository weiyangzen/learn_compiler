# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.h

## Purpose
`otx2_xsk.h` declares the AF_XDP zero-copy interface shared between queue setup, RX/TX datapath, and XSK control code in the OcteonTX2 NIC driver.

## Important APIs/Data Structures
The header forward-declares `struct otx2_nic` and `struct xsk_buff_pool`, then declares pool setup, enable, disable, RX buffer allocation, wakeup, zero-copy NAPI handling, and SQ XSK attachment helpers.

## Control Flow
The header has no executable flow. It defines call boundaries: setup paths invoke pool setup/enable/disable, RX refill invokes XSK buffer allocation, NAPI invokes zero-copy TX handling, and queue initialization attaches XSK pools.

## Dependencies
Consumers must provide definitions for `otx2_nic`, `otx2_pool`, `otx2_snd_queue`, `xsk_buff_pool`, and queue IDs. The implementation depends on Linux XDP socket APIs.

## Integration Points
`otx2_xsk.c` implements the declarations. `otx2_txrx.c` uses `otx2_zc_napi_handler()`, `otx2_xsk_pool_alloc_buf()`, and `otx2_attach_xsk_buff()` through this interface.

## Risks
The API assumes queue IDs are valid for both RX and TX queue spaces. Callers must coordinate pool lifetime with NAPI, DMA mapping, and interface state to avoid stale `xsk_pool` pointers.

## Test/Build Signals
Build signals are successful compilation of `otx2_txrx.c` and `otx2_xsk.c` with matching prototypes. Runtime signals are successful AF_XDP bind/unbind and XSK wakeups on configured queues.
