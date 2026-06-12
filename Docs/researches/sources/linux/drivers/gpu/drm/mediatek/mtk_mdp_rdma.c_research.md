# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_mdp_rdma.c

## Purpose
Implements a MediaTek MDP RDMA display component that reads framebuffer memory, converts selected formats/colorspaces, configures FIFO thresholds, and feeds the display pipeline.

## Important APIs/Data Structures
`struct mtk_mdp_rdma` holds MMIO base, module clock, and CMDQ register base. `enum rdma_format` maps DRM formats to hardware source formats. Exported helpers include `mtk_mdp_rdma_config()`, start/stop, format list accessors, runtime power on/off, and clock enable/disable.

## Control Flow
Probe maps registers, gets the clock, optionally gets CMDQ client register data, enables runtime PM, and registers as a component. Configuration first programs FIFO/GMCIF behavior, then sets source format/swap/10-bit flags, alpha output mode, base address, pitch, compression-off state, simple output mode, optional YUV-to-RGB CSC, source offset, source size, and clip size. Start sets enable; stop clears enable and pulses reset.

## Dependencies
Uses DRM fourcc format metadata, platform resources, clk, component framework, runtime PM, CMDQ, and MediaTek DDP write helpers.

## Integration Points
Higher-level MediaTek display code supplies `struct mtk_mdp_rdma_cfg` from plane/framebuffer state and issues CMDQ-backed register writes. The component model lets the DRM master bind this hardware block into a display path.

## Risks
Only a fixed format list is advertised, while conversion code handles additional 10-bit formats, so callers must align advertised and accepted formats. Address/pitch math assumes a single packed plane. CSC only distinguishes BT.709 and BT.601.

## Test/Build Signals
Build requires MediaTek DDP/CMDQ headers and DRM format helpers. Runtime signals include successful component add, runtime PM resume, clock enable, correctly programmed frame address/stride, and clean reset on stop.
