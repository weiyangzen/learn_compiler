# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_queue_common.c

## Purpose
This file implements reusable DMA page-array allocation for HINIC3 queues. It abstracts the allocation, initialization, and freeing of aligned coherent pages that back WQ elements and other queue-like hardware rings.

## Important APIs and Data Structures
The exported APIs are `hinic3_queue_pages_init`, `hinic3_queue_pages_alloc`, and `hinic3_queue_pages_free`. They operate on `struct hinic3_queue_pages`, which stores the allocated page array, page size, page count, element-size shift, and elements-per-page shift.

## Control Flow
`hinic3_queue_pages_init` computes elements per page from page size and element size, clamps it to queue depth, resets the page pointer, stores the page size, derives the number of pages, and records shift values with `ilog2`. `hinic3_queue_pages_alloc` allocates the metadata array, defaults alignment to page size when the caller passes zero, then allocates each aligned coherent page with `hinic3_dma_zalloc_coherent_align`. On partial failure it frees already allocated pages through `__queue_pages_free`. `hinic3_queue_pages_free` frees all pages and clears the array pointer.

## Dependencies
The file depends on `hinic3_hwdev.h` for the device pointer and aligned DMA helpers, plus Linux device allocation and kernel memory APIs. It uses helper macros such as `kzalloc_objs`, `min`, `max`, and `ilog2`.

## Integration Points
`hinic3_wq.c` uses this layer to create SQ/RQ work queue backing pages before building the HINIC3 chip logical address mapping. `hinic3_queue_common.h` provides `get_q_element`, which relies on the layout initialized here.

## Risks
The shift-based element lookup assumes `elem_size` and computed `elem_per_page` are powers of two; callers must pass compatible sizes. `num_pages` is calculated from `q_depth / elem_per_page` and assumes exact division for supported queue depths. Allocation failure cleanup is correct for partial pages, but callers must not call free on uninitialized `qpages` state.

## Test/Build Signals
Build coverage comes from HINIC3 WQ compilation. Runtime signals include successful SQ/RQ page allocation at supported depths, correct descriptor addressing across page boundaries, and clean failure unwinding under allocation pressure.
