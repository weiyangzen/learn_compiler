# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-pool.c

## Purpose

`ipu3-css-pool.c` implements small circular pools of DMA-mapped CSS parameter buffers. The CSS parameter queue needs to retain several recent parameter sets while firmware consumes them, so this file provides fixed-size recycling, cleanup, and resize helpers around `struct imgu_css_pool`.

## Important APIs/Data Structures

- `imgu_css_dma_buffer_resize()` grows an existing `struct imgu_css_map` when the current allocation is too small.
- `imgu_css_pool_init()` initializes all `IPU3_CSS_POOL_SIZE` entries and optionally allocates a DMA buffer for each entry.
- `imgu_css_pool_cleanup()` frees every entry's DMA mapping.
- `imgu_css_pool_get()` advances the circular write pointer and marks the new slot valid.
- `imgu_css_pool_put()` rolls back the most recent `get` and marks that slot invalid.
- `imgu_css_pool_last()` returns the nth map from the current last entry or a static null map when that entry is invalid.

## Control Flow

Pool initialization clears validity for every entry and allocates each buffer unless the requested size is zero. On allocation failure it calls cleanup and returns `-ENOMEM`.

During parameter submission, callers call `imgu_css_pool_get()` before writing a new pool entry. If subsequent parameter generation or queueing fails, `imgu_css_pool_put()` reverses the logical allocation. Consumers use `imgu_css_pool_last(pool, 0)` for the newest map and `imgu_css_pool_last(pool, 1)` for the previous map, allowing parameter generators to inherit old settings.

`imgu_css_dma_buffer_resize()` is used before streaming to adapt preallocated buffers to firmware-selected sizes. It frees the old map and allocates a larger one only when `map->size < size` and the map has a virtual address.

## Dependencies

This file depends on `ipu3-css-pool.h` for pool/map definitions, `ipu3-dmamap.h` for allocation/free operations, and `ipu3.h` for `struct imgu_device` access to `pci_dev` logging.

## Integration Points

`ipu3-css.c` uses pools for `parameter_set_info`, accelerator parameters, GDC tables, obgrid tables, and per-memory `PARAM_CLASS_PARAM` blobs. `ipu3-css-params.c` relies on `imgu_css_pool_last()` semantics through the CSS core to obtain old values and newly allocated destinations.

## Risks

The pool size is fixed at four entries. If firmware or host queue latency requires more retained parameter sets, the oldest valid entry can be recycled while still needed. `imgu_css_pool_last()` warns when `n >= IPU3_CSS_POOL_SIZE` but still computes an index, so callers must keep `n` bounded.

`imgu_css_dma_buffer_resize()` only grows existing mapped buffers. A zero-sized or unallocated map will not be allocated by resize, so callers must ensure pool initialization matches later resize expectations.

## Test/Build Signals

Build success verifies the DMA map and pool type interface. Runtime signals include successful `imgu_css_pipeline_init()` pool allocation, successful default and repeated parameter submissions, no `-ENOMEM` during binary setup, and correct rollback when parameter queueing returns `-EBUSY`.
