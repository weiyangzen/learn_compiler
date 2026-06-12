# Research: sources/linux/include/linux/soc/mediatek/mtk-mmsys.h

## Purpose
Declares MediaTek MMSYS display/multimedia routing and configuration helpers for DDP component graphs, DPI format setup, merge/HDR/mixer configuration, and VPP resize controls.

## Important APIs/Data Structures
`enum mtk_dpi_out_format_con` describes DPI output formats. `enum mtk_ddp_comp_id` lists DDP components such as OVL, RDMA, WDMA, DSI, DPI, DSC, MERGE, MDP RDMA, padding, and post-processing blocks. APIs connect/disconnect components and configure DPI, merge async, HDR, mixer input, channel swap, VPP resize merge, and DCM; several accept `struct cmdq_pkt`.

## Control Flow
Display drivers select a component path, call connect/disconnect as pipelines enable or disable, and apply format or block-specific configuration immediately or through CMDQ packets.

## Dependencies
Depends on mailbox/CMDQ types and MediaTek display component IDs. A provider device represents the MMSYS register block.

## Integration Points
DRM display pipelines and MediaTek multimedia drivers use this as the routing/configuration layer between component drivers and MMSYS register programming.

## Risks
Component IDs are SoC data indexes; wrong IDs or paths route frames incorrectly. CMDQ-backed config must be synchronized with display atomic/vblank state.

## Test/Build Signals
Build signals are MediaTek DRM/MMSYS users compiling. Runtime signals include display pipelines enabling, DDP paths connecting/disconnecting cleanly, and CMDQ-programmed changes matching frame output.
