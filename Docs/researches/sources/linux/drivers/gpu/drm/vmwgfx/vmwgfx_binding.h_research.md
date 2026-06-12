# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_binding.h

## Purpose
`vmwgfx_binding.h` declares the context binding tracking model used by vmwgfx to remember which resources are bound to a context and to scrub or rebind those resources when contexts or backing resources are evicted.

## Important APIs/Data Structures
- `enum vmw_ctx_binding_type` enumerates legacy shader/RT/texture bindings and DX shader, render-target, shader-resource, stream-output, vertex/index buffer, UAV, and stream-output object bindings.
- `struct vmw_ctx_bindinfo` is the base metadata for one binding, with context/resource list links, resource pointers, binding type, and scrub state.
- Derived structs store device command fields: texture stage, shader slot, constant-buffer range, view slot, stream-output target range, vertex buffer offset/stride, index format, UAV index, and stream-output object slot.
- `struct vmw_dx_shader_bindings` groups per-shader shader, constant-buffer, shader-resource, and dirty bitmaps.
- Public functions allocate/free/reset binding states, add bindings, commit staged states, scrub/kill resource lists, rebind all scrubbed bindings, and classify dirtying binding types.

## Control Flow
Execbuf and resource code prepare `vmw_ctx_bindinfo` records, add them to a staged or persistent `vmw_ctx_binding_state`, then commit staged records after command submission. Eviction or destruction calls scrub/kill APIs, which issue device commands or mark dirty batched commands before removing list links. Revalidation can call `vmw_binding_rebind_all()` to emit rebind commands for scrubbed resources that still have valid device IDs.

## Dependencies
The header uses Linux lists, SVGA3D register definitions, and forward declarations for `vmw_private`, `vmw_resource`, and `vmw_ctx_binding_state`. It depends on command constants such as `SVGA3D_DX_MAX_CONSTBUFFERS`, `SVGA3D_DX_MAX_SRVIEWS`, and `SVGA3D_DX11_1_MAX_UAVIEWS`.

## Integration Points
`vmwgfx_context.c` stores one binding state per context and exposes it through `vmw_context_binding_state()`. `vmwgfx_binding.c` implements the declared API. Resource destructors and eviction code call `vmw_binding_res_list_scrub()` or `vmw_binding_res_list_kill()` through each resource's binding list.

## Risks
The data structures store non-refcounted context and resource pointers, so callers must hold the global binding mutex and maintain resource lifetime separately. Adding a new binding type requires updating enum limits, derived storage, dirtying classification, implementation tables, and build assertions together.

## Test/Build Signals
Compile-time coverage should catch missing SVGA constants and enum/table mismatches. Runtime tests should bind, scrub, rebind, and destroy each binding type, especially dirtying bindings such as render targets, depth-stencil views, stream-output targets, and UAVs.
