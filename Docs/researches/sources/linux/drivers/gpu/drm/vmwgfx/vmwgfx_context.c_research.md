# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_context.c

## Purpose
`vmwgfx_context.c` implements user-visible 3D context resources: legacy contexts, guest-backed contexts, and DX contexts. It wires contexts into the generic resource framework, TTM object handles, binding-state tracking, command-buffer resource managers, cotables, and DX query MOB association.

## Important APIs/Data Structures
- `struct vmw_user_context` embeds a `ttm_base_object`, `vmw_resource`, binding state, command-buffer resource manager, cotable array, cotable lock, and DX query MOB pointer.
- Resource function tables define legacy, guest-backed, and DX context behavior.
- Ioctl entry points include `vmw_context_define_ioctl()`, `vmw_extended_context_define_ioctl()`, and `vmw_context_destroy_ioctl()`.
- Accessors expose binding lists/states, context command-buffer resource managers, cotables, and DX query MOBs.
- Create/bind/unbind/destroy callbacks emit SVGA legacy, GB, and DX context commands.

## Control Flow
Context definition allocates `vmw_user_context`, initializes a vmwgfx resource, creates GB/DX support objects when MOBs are available, registers a non-shareable TTM base object, returns the base handle, and drops temporary references. Legacy contexts emit define/destroy commands immediately. Guest-backed and DX contexts allocate hardware IDs lazily, bind their backing MOBs during validation, scrub bindings and cotables on unbind, optionally read back state, bind invalid MOB IDs to detach, fence the backing BO, and release IDs on destroy.

## Dependencies
The file depends on `vmwgfx_binding.h`, `vmwgfx_bo.h`, `vmwgfx_drv.h`, `vmwgfx_resource_priv.h`, TTM placement, the TTM object manager, command reservation macros, fence helpers, cotable allocation/scrub APIs, and device capability helpers such as `has_sm4_context()` and `has_sm5_context()`.

## Integration Points
User-space receives context IDs as TTM object handles and releases them via `ttm_ref_object_base_unref()`. Execbuf and resource code use `vmw_context_binding_state()`, `vmw_context_res_man()`, and `vmw_context_cotable()`. `vmwgfx_binding.c` and `vmwgfx_cotable.c` rely on this module for context-owned state and lock discipline.

## Risks
Context unbind and destroy paths coordinate `cmdbuf_mutex`, `binding_mutex`, resource reservations, cotable locks, and fences; lock ordering is central. Cotable references are protected by a spinlock and may race with destruction, so users take `reference_unless_doomed`. DX query MOB pointers are partly non-refcounted and protected by `binding_mutex`. The source snapshot contains duplicated lines in error logging and a duplicated `if (readback)` fragment, which should be treated as build-review signals.

## Test/Build Signals
Tests should cover unsupported DX context rejection, legacy and MOB-backed context define/destroy, GB and DX bind/unbind with readback true/false, cotable allocation for SM4 versus SM5, file-close destruction, query MOB bind/unbind, and binding-state scrub ordering. Build needs all SVGA context command structures and vmwgfx resource hooks.
