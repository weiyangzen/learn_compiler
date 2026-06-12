# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_binding.c

## Purpose
`vmwgfx_binding.c` implements the context binding manager. It tracks resource-to-context associations so the driver can scrub bindings before resource eviction, scrub all bindings during context swapout, and later rebind resources after validation.

## Important APIs/Data Structures
- `struct vmw_ctx_binding_state` owns fixed storage for all supported binding slots, a live binding list, dirty bitmaps, and a scratch command buffer.
- `struct vmw_binding_info` maps each `vmw_ctx_binding_type` to derived struct size, offset table, and scrub/rebind function.
- `vmw_binding_add()`, `vmw_binding_state_commit()`, `vmw_binding_state_scrub()`, `vmw_binding_state_kill()`, `vmw_binding_res_list_scrub()`, and `vmw_binding_rebind_all()` are the central lifecycle APIs.
- Scrub functions either immediately emit SVGA commands or mark dirty state for batched commands such as shader resources, render targets, stream-output targets, vertex buffers, and UAVs.

## Control Flow
Bindings are stored in type-specific arrays inside the context state. `vmw_binding_loc()` computes the slot address from the static offset table; adding a binding drops any previous binding in that slot, copies the typed metadata, and puts it on the context list. Commit transfers staged bindings into the persistent context state and links them onto each resource's binding list. Scrubbing walks the context or resource list, invokes the type-specific scrub function, marks entries scrubbed, and flushes delayed dirty command batches. Rebinding walks scrubbed entries and emits the same type-specific command with `rebind=true`.

## Dependencies
This file depends on `vmwgfx_drv.h`, `vmwgfx_binding.h`, SVGA3D command definitions, bitmap helpers, lists, `vzalloc/vfree`, and command reservation macros such as `VMW_CMD_RESERVE` and `VMW_CMD_CTX_RESERVE`. It calls back into `vmw_context_binding_state()` and uses resource IDs from `struct vmw_resource`.

## Integration Points
`vmwgfx_context.c` allocates one binding state per context and calls scrub during guest-backed or DX context unbind. Resource eviction/destruction paths use each resource's binding list. Execbuf validation uses staged binding states and commits them after command submission.

## Risks
The module assumes all binding-manager data is protected externally by `dev_priv->binding_mutex`; internal list operations do not take their own lock. The offset-table design is fast but fragile when adding enum values or changing struct layout. Dirty batched emitters depend on `vmw_cbs_context()` finding a context from the first binding, so empty-list dirty state would be invalid. The source snapshot includes duplicated lines in a couple of spots, which are clear build-review signals.

## Test/Build Signals
`vmw_binding_build_asserts()` contains `BUILD_BUG_ON()` checks for shader counts, view buffer capacity, and scratch-buffer size. Tests should cover legacy and DX scrub paths, batched dirty emission, staged commit transfer, resource-list kill, and `vmw_binding_dirtying()` classification. Build should flag syntax issues from duplicated fragments if this source is compiled as-is.
