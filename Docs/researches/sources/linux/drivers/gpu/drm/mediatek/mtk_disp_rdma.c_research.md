# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_rdma.c

## Purpose

This file implements the MediaTek DISP_RDMA block, which reads framebuffer memory and feeds the display pipeline. It manages memory-mode format programming, source address and pitch, FIFO thresholds, vblank interrupts, clocks, runtime PM registration, and platform/component binding.

## Important APIs/Data Structures

- `struct mtk_disp_rdma_data` describes FIFO size and supported DRM formats for a hardware variant.
- `struct mtk_disp_rdma` stores the clock, MMIO base, CMDQ metadata, matched SoC data, optional vblank callback state, and optional FIFO-size override.
- Public helpers include `mtk_rdma_register_vblank_cb`, `mtk_rdma_enable_vblank`, format queries, clock start/stop, `mtk_rdma_config`, `mtk_rdma_layer_nr`, and `mtk_rdma_layer_config`.
- `mt8173_formats` lists supported RGB and packed YUV memory formats.
- Register fields cover interrupt status, global memory/engine mode, output size, YUV-to-RGB matrix, memory format, pitch, GMC, FIFO thresholds, and memory start address.

## Control Flow

- Probe gets the IRQ, clock, MMIO, CMDQ metadata if available, optional `mediatek,rdma-fifo-size`, clears interrupts, requests the IRQ, stores match data, enables runtime PM, and registers as a component.
- The IRQ handler clears interrupt status and dispatches the registered vblank callback if one exists.
- `mtk_rdma_config()` programs output width and height, selects either device-tree override or match-data FIFO size, and writes FIFO underflow enable, pseudo size, and output threshold.
- `mtk_rdma_layer_config()` converts the single layer's DRM format into RDMA memory format bits, enables a BT.601 YUV-to-RGB matrix for UYVY/YUYV, writes source address and pitch, sets GMC, and enables memory mode.
- Start and stop toggle `RDMA_ENGINE_EN` in the global control register.

## Dependencies

- DRM FourCC definitions.
- Linux clock, component, module, OF, platform, PM runtime, IRQ, and CMDQ support.
- Local Mediatek CRTC, DDP, display, DRM, and plane state types.
- Command queue writes are mediated by `mtk_ddp_write*()` helpers.

## Integration Points

- RDMA is a CRTC path component in many SoC arrays in `mtk_drm_drv.c`.
- Plane and CRTC code rely on the one-layer RDMA interface for memory-to-display paths, especially external paths with no OVL.
- Vblank callbacks tie RDMA frame-end interrupts into DRM vblank handling.
- Device tree can override FIFO sizing through `mediatek,rdma-fifo-size`.

## Risks

- Format conversion defaults to RGB565 for unknown formats, so upstream format validation must prevent unsupported formats from reaching `mtk_rdma_layer_config()`.
- Pitch is truncated to 16 bits, matching the register layout but risking incorrect programming for oversized buffers.
- FIFO threshold math depends on accurate FIFO size data; a bad override can cause underflow or latency issues.
- YUV matrix behavior is hardcoded to BT.601-to-RGB for packed YUV formats.
- The source contains duplicated comment text and an empty-looking extra blank return area, minor signals for code hygiene review.

## Test/Build Signals

- Build should verify all compatible match-data entries and CMDQ conditionals.
- Runtime tests should exercise RGB565, RGB888, XRGB/ARGB byte orders, UYVY, and YUYV memory formats.
- Vblank tests should verify frame-end interrupt enable/disable and callback dispatch.
- Stress modes should watch for FIFO underflow interrupts and confirm that FIFO override values change `DISP_REG_RDMA_FIFO_CON`.
