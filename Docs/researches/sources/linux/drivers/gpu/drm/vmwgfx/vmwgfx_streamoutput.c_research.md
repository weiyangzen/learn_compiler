# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_streamoutput.c

## Purpose
This file implements DX stream-output resources as command-buffer-managed vmwgfx resources. It tracks stream-output state objects, binds and unbinds their MOB backing, and keeps cotable membership consistent across command submission, eviction, and context teardown.

## Important APIs/data structures
`struct vmw_dx_streamoutput` embeds `struct vmw_resource` and records the owning context, cotable resource, cotable list node, user ID, MOB size, and committed state. `vmw_dx_streamoutput_func` declares resource behavior: MOB-backed, non-evictable, command-buffer-managed, with create, bind, unbind, and commit-notify callbacks. Exported APIs are `vmw_dx_streamoutput_lookup()`, `vmw_dx_streamoutput_add()`, `vmw_dx_streamoutput_set_size()`, `vmw_dx_streamoutput_remove()`, and `vmw_dx_streamoutput_cotable_list_scrub()`.

## Control flow
`vmw_dx_streamoutput_add()` allocates the wrapper, references the context cotable, initializes the resource, and stages it in the command-buffer resource manager. Commit notification marks the resource committed and adds it to the cotable list, or removes it on rollback/removal. Bind/create paths call `vmw_dx_streamoutput_unscrub()` to emit `SVGA_3D_CMD_DX_BIND_STREAMOUTPUT` with the MOB ID, offset, and size. Unbind and cotable scrub call `vmw_dx_streamoutput_scrub()` to bind `SVGA3D_INVALID_ID`, detach the list node, and fence the backing BO.

## Dependencies
It depends on vmwgfx resource internals, command-buffer resource management, cotables, binding mutex serialization, TTM validation buffers, vmwgfx BO fencing, and SVGA3D DX stream-output command definitions.

## Integration points
Command parsing code creates and removes these resources while processing DX define/destroy stream-output commands. Context cotables own the hardware-visible object list, and context teardown or cotable unbind invokes the scrub callback.

## Risks
Correctness depends on `committed`, `res->id`, and `cotable_head` staying synchronized. Binding assumes the backing BO has already been validated into `VMW_PL_MOB`. Error paths that fail after partial command emission can leave hardware/resource state divergent if not paired with the command-buffer manager's commit/rollback.

## Test/build signals
Build coverage comes from vmwgfx DX support. Runtime tests should create stream-output objects, bind MOBs, evict/unbind, remove objects before and after commit, and destroy contexts while stream-output resources remain referenced.
