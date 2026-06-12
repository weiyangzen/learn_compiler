# Research: sources/linux/drivers/net/ethernet/sfc/tx_common.h

## Purpose
This header declares shared transmit helper APIs used by the SFC transmit implementation, TSO paths, NIC-specific code, and queue lifecycle code.

## Important APIs/Data Structures
It declares TX queue probe/init/fini/remove, buffer dequeue, completion handling, unwind, DMA chunk mapping, TSO header length calculation, SKB data mapping, maximum descriptor estimation, and software TSO fallback. It also defines `efx_tx_buffer_in_use()` and declares `efx_separate_tx_channels`.

## Control Flow
The header has minimal logic. `efx_tx_buffer_in_use()` treats a buffer as live when it has nonzero length or an option-descriptor flag, matching the completion code's handling of data and option descriptors.

## Dependencies
It depends on driver definitions for `struct efx_tx_queue`, `struct efx_tx_buffer`, `struct efx_nic`, SKBs, and DMA address types supplied by including translation units.

## Integration Points
`tx.c` uses mapping, unwind, fallback, and completion APIs. NIC-specific TX code uses lifecycle and descriptor sizing hooks. Queue setup code can consult `efx_separate_tx_channels` to control TX channel layout.

## Risks
The inline live-buffer test must stay aligned with every descriptor type that the TX path can place into the ring. New option descriptors must set `EFX_TX_BUF_OPTION` or completion code may treat them as spurious.

## Test/Build Signals
Build tests should ensure all TX source files include this header consistently. Runtime tests should verify completions across data descriptors, option descriptors, SKB markers, XDP frames, and teardown-drained buffers.
