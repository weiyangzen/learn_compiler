# Research: sources/linux/drivers/staging/media/ipu3/ipu3-dmamap.h

## Purpose

`ipu3-dmamap.h` declares the DMA/IOVA mapping helpers used by the IPU3 CSS driver. It is the public interface between CSS memory users and the lower-level IPU3 MMU mapper.

## Important APIs/Data Structures

- `imgu_dmamap_alloc()` and `imgu_dmamap_free()` manage driver-owned DMA buffers with both KVA and IPU3 IOVA mappings.
- `imgu_dmamap_map_sg()` and `imgu_dmamap_unmap()` manage mappings for externally owned scatterlist-backed buffers.
- `imgu_dmamap_init()` and `imgu_dmamap_exit()` initialize and tear down the IOVA domain.
- The central data structure is `struct imgu_css_map`, declared in `ipu3-css-pool.h` and passed through these prototypes.

## Control Flow

The header has no executable logic. Its intended flow is device-level `init`, per-buffer alloc/map and free/unmap operations during CSS setup/streaming, and device-level `exit` during teardown.

## Dependencies

The header forward-declares `struct imgu_device` and `struct scatterlist`. Including code must already know `struct imgu_css_map`, usually through `ipu3-css-pool.h` or `ipu3-css.h`.

## Integration Points

`ipu3-css.c` and `ipu3-css-pool.c` consume this API. `ipu3-dmamap.c` implements it using `ipu3-mmu.c` APIs and the kernel IOVA allocator.

## Risks

The API separates allocated buffers from scatterlist mappings, but both use `struct imgu_css_map`. Callers must match `alloc/free` and `map_sg/unmap` correctly. The header does not encode ownership or KVA availability in the type system.

## Test/Build Signals

Compile success of CSS and DMA map sources verifies declarations. Runtime signals include correct allocation/free during CSS init/cleanup and correct map/unmap for queued video buffers.
