# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_so.h

## Purpose
This header defines the public interface for vmwgfx DX view and state-object tracking. It classifies shader/resource views and state objects, maps SVGA3D command IDs to those classes, and declares helpers used by command-buffer resource management.

## Important APIs/data structures
`enum vmw_view_type` covers SRV, RTV, DSV, and UAV view classes. `enum vmw_so_type` covers element layouts, blend/depth/rasterizer/sampler states, and stream output objects. `union vmw_view_destroy` captures the assumption that all destroy-view command payloads are one `u32` view ID. The exported arrays map local enums to SVGA cotables and destroy commands. The key APIs are `vmw_view_add`, `vmw_view_remove`, `vmw_view_lookup`, `vmw_view_srf`, `vmw_view_dirtying`, and cotable/surface list destroy helpers.

## Control flow
The inline `vmw_view_cmd_to_type()` decodes create and destroy command IDs into view classes, with explicit handling for UAV and DSV v2. `vmw_so_cmd_to_type()` uses a switch over DX define/destroy command IDs. Callers parse command streams, classify resources, then call the add/remove/lookup routines implemented in `vmwgfx_so.c`.

## Dependencies
The file depends on SVGA3D command constants and structs, `SVGACOTableType`, vmwgfx resource types, and Linux list/resource declarations supplied by surrounding vmwgfx headers.

## Integration points
It is consumed by command validation, surface/view lifetime management, cotable cleanup, and stream output handling. Surface destruction paths use `vmw_view_surface_list_destroy()` to tear down views referencing a surface.

## Risks
The command-to-type helpers rely on SVGA command ID layout remaining stable. The destroy union also assumes all destroy payloads remain a single `u32`; any ABI drift would break parsing unless the implementation's build assertions catch it.

## Test/build signals
Build coverage comes from compiling vmwgfx with SVGA3D DX support. Useful tests exercise command-buffer creation/destruction of SRV/RTV/DSV/UAV objects, cotable cleanup, and unknown command rejection.
