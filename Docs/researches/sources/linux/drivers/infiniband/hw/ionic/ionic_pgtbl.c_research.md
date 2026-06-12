# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_pgtbl.c

## Purpose
`ionic_pgtbl.c` builds the DMA page-table buffer representation passed to Ionic firmware for memory-backed RDMA objects. It supports direct translation for single-page/contiguous mappings and an allocated DMA-mapped table of page DMA addresses for multi-page mappings.

## Important APIs/Data Structures
Exported functions are `ionic_pgtbl_dma()`, `ionic_pgtbl_off()`, `ionic_pgtbl_page()`, `ionic_pgtbl_init()`, and `ionic_pgtbl_unbuf()`. The central structure is `struct ionic_tbl_buf`, which tracks table limit, page count, byte size, CPU table pointer, DMA address, and page-size shift. User memory is consumed through `struct ib_umem` and `rdma_umem_for_each_dma_block()`.

## Control Flow
`ionic_pgtbl_init()` clears the buffer, derives page count and page size from `ib_umem` when present, validates a positive limit, allocates a DMA-mapped table only when more than one page is needed, then fills entries from either the umem DMA blocks or a single DMA address. On error it unmaps/frees any table buffer.

`ionic_pgtbl_page()` appends one DMA page address to either `tbl_buf` or `tbl_dma`. `ionic_pgtbl_dma()` returns the firmware-visible DMA address: zero for empty, table DMA for multi-page, or the direct page DMA plus virtual-address page offset for a single page. `ionic_pgtbl_off()` returns the intra-page offset only for table-backed mappings. `ionic_pgtbl_unbuf()` unmaps the table if present, frees it, and clears the structure.

## Dependencies
The file depends on DMA mapping APIs, RDMA umem block iteration, and `ionic_ibdev` for the DMA device. It relies on page-size values being powers of two because it uses `order_base_2()` and bit masks.

## Integration Points
Control-path MR/CQ/QP creation code uses these helpers to describe user or kernel queue/memory buffers in admin commands defined by `ionic_fw.h`. `ionic_ibdev.h` publishes the prototypes. Firmware receives either a direct DMA address or a DMA address of the table, plus map count and page-size metadata.

## Risks
Incorrect `limit`, `page_size`, or umem block count can produce truncated or overrun page tables. Direct single-page mode stores the DMA address in `tbl_dma` without allocating `tbl_buf`, so callers must interpret fields consistently. DMA mapping errors must be handled before issuing admin commands. `ionic_pgtbl_dma()` uses virtual address offset only for single-page mappings; callers must pass the same VA basis that firmware expects.

## Test/Build Signals
Build signals include RDMA umem iteration API compatibility. Runtime tests should cover single direct DMA, multi-page kernel/user mappings, table allocation failure, over-limit insertion returning `-ENOMEM`, teardown unmapping exactly once, and firmware create commands succeeding with both direct and table-backed buffers.
