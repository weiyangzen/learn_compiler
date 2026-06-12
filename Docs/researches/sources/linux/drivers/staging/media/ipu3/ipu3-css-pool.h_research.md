# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-pool.h

## Purpose

`ipu3-css-pool.h` defines CSS DMA mapping records and fixed-size circular pools used to hold firmware-visible parameter buffers. It also declares the pool lifecycle and access helpers implemented in `ipu3-css-pool.c`.

## Important APIs/Data Structures

- `IPU3_CSS_POOL_SIZE` is four, setting the number of retained entries per parameter pool.
- `struct imgu_css_map` records a buffer's byte size, kernel virtual address, IOVA/DMA address visible to IPU3, and backing pages.
- `struct imgu_css_pool` contains four `{ param, valid }` entries plus `last`, the circular write pointer.
- Declared APIs are `imgu_css_dma_buffer_resize()`, `imgu_css_pool_cleanup()`, `imgu_css_pool_init()`, `imgu_css_pool_get()`, `imgu_css_pool_put()`, and `imgu_css_pool_last()`.

## Control Flow

The header has no executable flow, but it defines the state machine used by the implementation: initialize entries, advance `last` with `get`, optionally roll back with `put`, and retrieve recent entries with `last`.

## Dependencies

The header forward-declares `struct device` and `struct imgu_device`, and uses kernel types including `size_t`, `dma_addr_t`, `struct page`, `bool`, and `u32` that must be available from including contexts.

## Integration Points

`struct imgu_css_map` is shared by the CSS core, DMA mapper, pool implementation, firmware binary mappings, ABI buffer mappings, and auxiliary frame allocations. `struct imgu_css_pool` is embedded in `struct imgu_css_pipe` in `ipu3-css.h`.

## Risks

Because `struct imgu_css_map` is the common ownership record for both allocated buffers and mapped scatterlists, callers must know whether `vaddr`/`pages` are valid before freeing or unmapping. The pool API exposes `const struct imgu_css_map *` for lookup but leaves synchronization to higher-level CSS code.

## Test/Build Signals

Compile success across `ipu3-css.c`, `ipu3-css-pool.c`, and `ipu3-dmamap.c` verifies type compatibility. Runtime coverage comes from CSS initialization, pipeline setup, repeated parameter updates, and cleanup without leaked IOVA mappings or invalid frees.
