# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.c

## Purpose
Implements common utility functions for MediaTek vcodec: register-base lookup, VDEC system register writes, DMA memory allocation/free, decoder hardware-device lookup, and current-decoder-context assignment/retrieval.

## Important APIs/Data Structures
Exports `mtk_vcodec_get_reg_addr`, `mtk_vcodec_write_vdecsys`, `mtk_vcodec_mem_alloc`, `mtk_vcodec_mem_free`, `mtk_vcodec_get_hw_dev`, `mtk_vcodec_set_curr_ctx`, and `mtk_vcodec_get_curr_ctx`. Debug globals `mtk_vcodec_dbg` and `mtk_v4l2_dbg_level` are exported when debugfs is enabled.

## Control Flow
Register lookup bounds-checks the requested index. VDEC system writes use `regmap_write` when the new syscon layout exists, otherwise direct `writel`. DMA allocation/free chooses decoder or encoder platform device by reading the instance type from the private pointer. Current-context helpers update either main device `curr_ctx` or a child hardware device `curr_ctx` under `irqlock`.

## Dependencies
Uses Linux module, OF, regmap, DMA APIs, decoder/encoder private headers, decoder hardware header, and common utility header. Current-context logic depends on decoder platform data indicating subdevice support.

## Integration Points
Decoder IRQ handlers call `mtk_vcodec_get_curr_ctx`; decode paths set current context before kicking hardware. Codec interfaces use memory allocation helpers for firmware/shared buffers. PM and hardware code use hardware-device lookup for child decoders.

## Risks
DMA allocation uses `dma_alloc_attrs` with `DMA_ATTR_ALLOC_SINGLE_PAGES` but free uses `dma_free_coherent`, so allocation/free semantics must remain compatible for the target kernel. Generic private-pointer instance-type inspection is fragile. Invalid hardware index returns NULL and logs, so callers must handle it.

## Test/Build Signals
Runtime signals include valid register base pointers, successful VDEC sys writes, balanced DMA allocation/free logs, and IRQ handlers resolving the expected current context for each hardware index.
