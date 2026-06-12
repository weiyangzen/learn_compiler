# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_mdp_rdma.h

## Purpose
Defines the configuration structure used to program the MediaTek MDP RDMA component.

## Important APIs/Data Structures
`struct mtk_mdp_rdma_cfg` contains source pitch, base address, output width/height, source crop origin `x_left`/`y_top`, DRM format, and DRM color encoding.

## Control Flow
The header has no executable logic. It provides the data contract consumed by `mtk_mdp_rdma_config()`: callers fill geometry, memory layout, and color metadata before command queue programming.

## Dependencies
Uses basic integer types from the including context. The `fmt` and `color_encoding` fields are expected to use DRM fourcc and DRM color encoding values.

## Integration Points
The structure bridges higher-level plane/framebuffer state and the RDMA register writer. It is included by the RDMA implementation and by display pipeline code that prepares RDMA configuration.

## Risks
The structure has only one address and pitch, so it represents packed or single-plane use in this implementation. It does not encode modifiers, multi-plane chroma addresses, or explicit color range, so callers must avoid unsupported layouts.

## Test/Build Signals
Build signal is type availability for RDMA callers. Runtime validation is indirect through `mtk_mdp_rdma_config()` correctly interpreting each field for visible output.
