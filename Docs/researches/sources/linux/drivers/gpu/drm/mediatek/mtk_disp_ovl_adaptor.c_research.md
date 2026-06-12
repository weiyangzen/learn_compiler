# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_ovl_adaptor.c

## Purpose

This file implements the pseudo OVL adaptor used on newer MediaTek display systems. Instead of a single hardware OVL block, it coordinates ETHDR, MDP RDMA, MERGE, and PADDING components to present an overlay-like interface to the rest of the DRM pipeline.

## Important APIs/Data Structures

- `enum mtk_ovl_adaptor_comp_type` groups private child component types: ETHDR, MDP RDMA, MERGE, and PADDING.
- `enum mtk_ovl_adaptor_comp_id` enumerates the adaptor's private component slots, including one ETHDR, eight MDP RDMAs, four MERGEs, and eight PADDING blocks.
- `struct ovl_adaptor_comp_match` maps adaptor slots to DDP component IDs, OF aliases, and component operation tables.
- `struct mtk_disp_ovl_adaptor` stores child device pointers, the MMSYS device, and whether children have been bound.
- The exported adaptor API mirrors real OVL capabilities: layer config, config/start/stop, power and clock control, mode validation, vblank handling, format/blend queries, mutex add/remove, and MMSYS connect/disconnect.

## Control Flow

- Probe allocates adaptor state, scans the surrounding device tree for private child components, records each child device by alias-derived adaptor ID, builds a component match list, stores the MMSYS device from platform data, creates a component master, enables runtime PM, and registers the adaptor component.
- The adaptor master bind calls `component_bind_all()` for child components and then marks `children_bound`; the component bind defers until this flag is set.
- `mtk_ovl_adaptor_layer_config()` maps a logical layer to two MDP RDMA devices and one MERGE. It disables RDMA/MERGE/ETHDR layer state when the layer is off, otherwise aligns width, chooses single or dual pipe based on `MTK_OVL_ADAPTOR_RDMA_MAX_WIDTH`, configures merge and MMSYS async merge, programs left and optional right MDP RDMA, starts active pipes, stops inactive right pipes, and finally configures ETHDR blending.
- Power and clock enable iterate across all present children and unwind on failure.
- Connect/disconnect program MMSYS routes from MDP RDMA through MERGE to ETHDR and then to the next path component.

## Dependencies

- DRM FourCC and OF component matching helpers.
- Linux component, OF graph/platform, PM runtime, reset, clock, CMDQ, MMSYS, and mutex APIs.
- Local Mediatek component APIs from `mtk_disp_drv.h`, `mtk_ddp_comp.h`, `mtk_drm_drv.h`, `mtk_ethdr.h`, and MDP RDMA/MERGE/PADDING helpers declared elsewhere.
- Device tree aliases are required to map child nodes to fixed adaptor slots.

## Integration Points

- `mtk_drm_drv.c` creates a synthetic `mediatek-disp-ovl-adaptor` platform device when the dynamic or hardcoded path contains `DDP_COMPONENT_DRM_OVL_ADAPTOR`.
- CRTC and plane code can treat the adaptor as an OVL-like component through the exported `mtk_ovl_adaptor_*` helpers.
- The first MDP RDMA device is exposed as the DMA device for framebuffer allocation/import decisions.
- Vblank and blend mode support are forwarded to the ETHDR component; formats are forwarded to MDP RDMA.

## Risks

- Error unwind in `mtk_ovl_adaptor_clk_enable()` uses the current `comp` pointer while walking earlier indices, which risks disabling the wrong device if a later clock enable fails.
- Child discovery depends on alias IDs and private compatible matching; missing or misnumbered aliases can silently skip components or defer probing.
- The source snapshot shows apparent syntax issues: an extra `{` at `mtk_ovl_adaptor_start()` and a duplicated `mtk_ovl_adaptor_disconnect()` declaration. Those are strong build-failure signals unless corrected elsewhere.
- Width is aligned down to an even value for ETHDR; odd-width layers may lose one pixel of configured processing if the upstream path does not compensate.
- Only a subset of MDP RDMA routes are explicitly connected in `mtk_ovl_adaptor_connect()`, so component presence and route expectations must match the supported hardware topology.

## Test/Build Signals

- A plain build of this file should catch the visible brace/declaration defects in this snapshot.
- Probe tests need device trees with ETHDR, MDP RDMA, MERGE, and PADDING aliases to verify component discovery and binding.
- Atomic layer tests should cover disabled layers, widths below and above 1920 pixels, odd widths, and dual-pipe start/stop behavior.
- Runtime validation should inspect MMSYS route programming, mutex component add/remove, ETHDR vblank callbacks, and clock/power unwind paths.
