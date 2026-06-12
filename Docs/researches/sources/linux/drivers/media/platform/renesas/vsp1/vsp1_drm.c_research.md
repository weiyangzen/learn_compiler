# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_drm.c

## Purpose
This file implements the DRM/DU-facing VSP1 integration. It configures display pipelines, assigns RPF inputs and BRU/BRS blend resources, handles optional UIF CRC insertion, exports DU helper APIs, and commits display-list updates.

## Important APIs/data structures
Exported APIs include `vsp1_du_init()`, `vsp1_du_setup_lif()`, `vsp1_du_atomic_begin()`, `vsp1_du_atomic_update()`, `vsp1_du_atomic_flush()`, `vsp1_du_map_sg()`, and `vsp1_du_unmap_sg()`. It uses `struct vsp1_drm`, `struct vsp1_drm_pipeline`, RPF/WPF format state, BRx input state, and DU configuration structs from `<media/vsp1.h>`.

## Control flow
`vsp1_drm_init()` creates one pipeline per LIF with static WPF-to-LIF output entities. Atomic updates store per-RPF memory, format, crop, compose, color, alpha, and z-position. LIF setup configures input side, output side, starts runtime PM, commits an initial display list, and runs the pipeline. Atomic flush applies optional writeback, reconfigures inputs and CRC routing, dumps the pipeline, and commits a new display list.

## Dependencies
It depends on VSP1 entity, BRx, LIF, RWPF, pipeline, display-list, and UIF helpers. It also depends on DMA mapping for DU scatter-gather buffers and exported media VSP1 API structures.

## Integration points
The DU driver calls the exported symbols. `vsp1_drv.c` selects this path when userspace media-controller API is disabled and the IP is not VSPX Gen4. Frame-end callbacks report completion/writeback status and optional CRC to DU.

## Risks
BRU/BRS ownership is shared between pipelines and coordinated through a mutex plus wait queue; timeouts can leave suboptimal or stale resource assignment. Format setup relies on RPF source conversion to ARGB8888 before BRx blending. CRC/UIF insertion changes entity links dynamically.

## Test/build signals
Signals include successful exported-symbol linkage from DU, LIF enable/disable cycles, z-order composition changes, writeback completion, CRC reporting, and absence of BRx reconfiguration timeout warnings.
