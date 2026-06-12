# Research: sources/linux/drivers/net/ethernet/microchip/fdma/fdma_api.h

## Purpose

This header defines the public Frame DMA helper API for Microchip switchcore drivers. It documents the DCB/DB descriptor layout, exposes bitfield helpers, declares the FDMA state structures, and provides inline helpers for ring traversal, descriptor inspection, and contiguous data-pointer layout.

## Important APIs/Data Structures

- `struct fdma_db` contains a 64-bit dataptr and 64-bit status field.
- `struct fdma_dcb` contains a 64-bit nextptr, 64-bit info field, and up to `FDMA_DB_MAX` data blocks.
- `struct fdma_ops` contains callback hooks for filling DB dataptrs and DCB nextptrs.
- `struct fdma` stores user-private data, descriptor memory, DMA address, allocation size, current indexes, descriptor counts, DB size, channel id, and callbacks.
- Macros define DCB info/status fields such as data length, token, interrupt, SOF, EOF, DONE, and block offset.
- Inline helpers advance and reset indexes, get DCB/DB pointers, test frame availability, derive DMA/virtual addresses for contiguous layouts, and detect the last DCB.
- Function declarations cover DCB/DB initialization, allocation/free, and size calculation.

## Control Flow

The header's inline control flow is minimal but important for FDMA consumers. Callers use `fdma_has_frames()` to test the current DB's DONE bit, `fdma_db_next_get()` and `fdma_dcb_next_get()` to access current ring elements, `fdma_db_advance()` and `fdma_dcb_advance()` to move through work, and `fdma_dcb_is_reusable()` to decide whether more DBs remain in the current DCB.

## Dependencies

The header includes Linux bit, Ethernet-device, and types headers. It uses `dma_addr_t`, `XDP_PACKET_HEADROOM`, `PAGE_SIZE`-aligned sizing from the implementation, and Linux `BIT()`/`GENMASK()` conventions.

## Integration Points

- Included by `fdma_api.c` and by Microchip drivers that use shared FDMA descriptors.
- Callback fields integrate device-specific address mapping with shared descriptor initialization.
- Contiguous dataptr helpers integrate FDMA buffers with XDP headroom expectations.
- Exported function prototypes match symbols implemented by `fdma_api.c`.

## Risks

- `FDMA_DB_MAX` is 15, and `struct fdma_dcb` always contains that many DB slots; callers must keep `n_dbs <= FDMA_DB_MAX`.
- `fdma_dcb_is_reusable()` returns true while `db_index != n_dbs`, so callers must advance/reset DB indexes carefully to avoid off-by-one reuse.
- Inline pointer arithmetic assumes `fdma->dcbs` points to a layout that matches the selected allocation strategy.
- Status and info macros mask only low fields; callers must preserve unrelated bits if updating fields in place.

## Test/Build Signals

Compile signals include all FDMA users agreeing on descriptor layout and function prototypes. Behavioral tests should cover index wrapping, DONE detection, length extraction, contiguous DMA/virtual address calculation, and DCB linkage through `fdma_nextptr_cb()`.
