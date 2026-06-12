# Research: sources/linux/drivers/fpga/dfl-afu-dma-region.c

## Purpose
- Implements DMA buffer registration for DFL AFU ports.
- Pins userspace pages, validates physical contiguity, maps them for DMA, and tracks active IOVA regions in an rbtree.

## Important APIs/Data Structures
- `struct dfl_afu_dma_region` stores userspace address, length, IOVA, pinned pages, rbtree node, and in-use flag.
- Public helpers include `afu_dma_region_init()`, `afu_dma_region_destroy()`, `afu_dma_region_find()`, `afu_dma_map_region()`, and `afu_dma_unmap_region()`.
- Internal helpers pin/unpin pages, check contiguous PFNs, test IOVA containment, and add/remove regions from the AFU rbtree.

## Control Flow
- Mapping validates page alignment, length, and overflow; allocates a region; pins pages with locked-VM accounting; rejects non-contiguous physical pages; maps the first page as one DMA range; then inserts the region under `fdata->lock`.
- Unmapping locates the exact IOVA, rejects busy regions, removes it from the tree, unmaps DMA, unpins pages, and frees the region.
- Destroy walks all tracked regions, erases them, unmaps/unpins if needed, and frees memory during AFU release or device teardown.
- Region lookup walks the rbtree by IOVA and supports exact-start lookup when size is zero or containment lookup when size is nonzero.

## Dependencies
- Depends on AFU private structures in `dfl-afu.h`, DMA mapping APIs, page pinning, locked-memory accounting, rbtree helpers, and `fdata->lock`.
- Uses the parent DFL device for DMA mapping through `dfl_fpga_fdata_to_parent()`.

## Integration Points
- Called by AFU ioctls `DFL_FPGA_PORT_DMA_MAP` and `DFL_FPGA_PORT_DMA_UNMAP` in `dfl-afu-main.c`.
- Other AFU paths can use `afu_dma_region_find()` to validate that an IOVA range is registered before hardware use.

## Risks
- Only physically contiguous pinned pages are accepted; common fragmented userspace allocations will fail despite being valid for IOMMU-capable DMA in other contexts.
- Locked-VM accounting is tied to `current->mm`; cleanup must occur in a context where accounting reversal remains valid.
- Overflow and containment checks are critical because AFU hardware may DMA directly to the returned IOVA.
- `region->in_use` must be maintained by users outside this file to prevent unmapping active DMA.

## Test/Build Signals
- Build signal is inclusion in the `dfl-afu` composite object.
- Runtime tests should cover aligned and unaligned buffers, duplicate IOVAs, non-contiguous allocations, busy unmap rejection, release-time cleanup, and DMA mapping error paths.
