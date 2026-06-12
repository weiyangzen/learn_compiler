# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_fdma.h

## Purpose

This header defines the FDMA descriptor format, register offsets, ring sizes, buffer sizing constants, context structures, and public prototypes used by the Ocelot FDMA implementation.

## Important APIs/Data Structures

- DCB status macros describe block offset, processed/done (`PD`), abort, start/end-of-frame, and block length fields.
- FDMA register offsets define channel LLPs, previous LLPs, channel activation/disable/force-disable, error status, interrupt status, and interrupt enables.
- Channel IDs distinguish injection (`MSCC_FDMA_INJ_CHAN` 2) from extraction (`MSCC_FDMA_XTR_CHAN` 0).
- `struct ocelot_fdma_dcb` is the packed hardware descriptor: `llp`, `datap`, `datal`, and `stat`.
- `struct ocelot_fdma_tx_buf` and `struct ocelot_fdma_rx_buf` track software-owned SKBs, pages, offsets, and DMA addresses.
- `struct ocelot_fdma_tx_ring`, `struct ocelot_fdma_rx_ring`, and `struct ocelot_fdma` provide the driver-side ring and NAPI state.

## Control Flow

The header itself has no executable control flow. It establishes the layout consumed by `ocelot_fdma.c`: ring descriptors are allocated in coherent memory, RX pages are associated with extraction DCBs, TX SKBs are mapped into injection DCBs, and NAPI/IRQ state is stored in the top-level FDMA context.

## Dependencies

It includes `ocelot.h` for the Ocelot core type and references Linux networking, DMA, NAPI, SKB, and page types indirectly through the implementation. Consumers must honor the DCB packing and alignment expectations encoded by `OCELOT_DCBS_HW_ALLOC_SIZE`.

## Integration Points

`ocelot_net.c` sees the `ocelot_fdma_enabled` static key and calls FDMA init/deinit hooks for netdevs. Platform-specific probe code can call `ocelot_fdma_init()` and `ocelot_fdma_start()` when an FDMA register target and IRQ exist.

## Risks

Ring sizes and buffer sizes are compile-time constants, so changing them affects coherent memory layout and RX page-fragment assumptions. DCB status macros must remain consistent with hardware bit definitions. The RX buffer size uses half pages and reserves SKB shared-info space, so changes to alignment or page size assumptions can affect build_skb safety.

## Test/Build Signals

The header is validated through compilation of `ocelot_fdma.c` and `ocelot_net.c`. Runtime evidence is indirect: successful FDMA ring allocation, no descriptor alignment faults, stable RX/TX under load, and correct netdev teardown without leaked SKBs or pages.
