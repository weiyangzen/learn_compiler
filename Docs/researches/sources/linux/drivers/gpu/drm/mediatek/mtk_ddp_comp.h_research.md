# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_ddp_comp.h

## Purpose
This header defines the MediaTek DDP component abstraction used by CRTC, plane, and display-block code. It provides component type enums, the callback vtable, component instance structure, inline wrapper helpers, and prototypes for component discovery and CMDQ-aware register writes.

## Important APIs and Data Structures
`enum mtk_ddp_comp_type` names component classes such as AAL, CCORR, COLOR, OVL, RDMA, DSI, DPI, DP interface, and OVL adaptor. `struct mtk_ddp_comp_funcs` is the central vtable for power, clocks, config, start/stop, vblank, layers, color management, DMA-device lookup, formats, AFBC, graph connect/disconnect, mutex add/remove, encoder index, and mode validation. `struct mtk_ddp_comp` stores device, IRQ, component ID, encoder index, and function table.

## Control Flow
Callers use inline wrappers such as `mtk_ddp_comp_power_on()`, `mtk_ddp_comp_config()`, `mtk_ddp_comp_layer_config()`, and `mtk_ddp_comp_connect()` to safely call optional functions or defaults. Defaults include runtime PM for power, no-op clock/config/start/stop behavior, `MODE_OK` for mode validation, `DRM_MODE_ROTATE_0` for rotations, no formats/blend modes, and `comp->dev` as the DMA device.

## Dependencies
The header depends on IO, runtime PM, CMDQ, MMSYS, mutex, DRM modes, DRM rotation constants through consumers, and local plane/CRTC state types. It is included broadly across the MediaTek DRM implementation.

## Integration Points
`mtk_ddp_comp.c` populates function tables and initializes instances. `mtk_crtc.c` drives all hardware paths through these wrappers. Individual display drivers implement functions declared in `mtk_disp_drv.h` and referenced through this vtable.

## Risks
Optional callbacks make missing functionality fail silently as a no-op in many cases; this is useful for heterogeneous hardware but can hide bad match-table wiring. `mtk_ddp_comp_power_on()` contains an unreachable `return 0` after the runtime PM return, harmless but misleading. Header changes have large blast radius because the vtable is central.

## Test and Build Signals
Compile success across MediaTek DRM is the first signal. Runtime validation includes path enable/disable, component power/clock balancing, layer assignment, vblank callbacks, color management, encoder route updates, and CMDQ/direct write parity.
