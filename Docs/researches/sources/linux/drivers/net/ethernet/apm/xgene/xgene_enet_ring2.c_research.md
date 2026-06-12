# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_ring2.c

## Purpose
- This file implements the version 2 ring manager operations for the original X-Gene driver.
- It programs ring state layout, ring IDs, clear/setup paths, command increments, queue length reads, and interrupt coalescing for X-Gene2-style rings.

## Important APIs/Data Structures
- Internal helpers initialize state words, set ring type, set recombination buffer mode, write state registers, clear state, set ring IDs, clear descriptor ring IDs, clear rings, write commands, read ring length, and set coalescing.
- Exports `struct xgene_ring_ops xgene_ring2_ops` with config count, ring ID shift, setup, clear, command, length, and coalescing callbacks.

## Control Flow
- Main ops setup selects `xgene_ring2_ops` for `XGENE_ENET2` devices.
- Ring creation calls the ops setup callback to write ring state and descriptor IDs; datapath code calls wr_cmd/len/coalesce callbacks through `pdata->ring_ops`.
- Clear paths reset hardware state and descriptor ring IDs before freeing or reinitializing resources.

## Dependencies
- Depends on `xgene_enet_ring2.h`, `xgene_enet_main.h`, and shared ring structures/register helpers.
- Uses `xge`/X2 ring state constants for interrupt mailbox and coalescing programming.

## Integration Points
- Provides the ring-manager implementation selected by main for second-generation X-Gene hardware.
- Works with descriptor allocation and NAPI/IRQ mailbox handling in `xgene_enet_main.c`.

## Risks
- Ring state packing differs from ring1; wrong config count or field shift would send queues to the wrong owner or interrupt line.
- Interrupt mailbox and coalescing fields directly affect NAPI scheduling and latency.

## Test/Build Signals
- Build signal is `xgene_ring2_ops` resolving the extern declaration in `xgene_enet_ring2.h` and selection in main.
- Runtime signal is successful X-Gene2 probe with active RX/TX rings and working interrupts.
