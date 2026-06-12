# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_so.c

## Purpose
Manages shader-resource views and stream-output cotable metadata for vmwgfx DX command-buffer resources. It tracks views pointing to surfaces so they can be destroyed before their backing surfaces disappear and restored with context bindings.

## Important APIs/data structures
The core type is `vmw_view`, with immutable context/surface/cotable references, list links, view type/id, copied define command, and committed state. Public APIs include `vmw_view_add()`, `vmw_view_remove()`, `vmw_view_lookup()`, `vmw_view_srf()`, `vmw_view_dirtying()`, `vmw_view_cotable_list_destroy()`, `vmw_view_surface_list_destroy()`, plus exported arrays `vmw_view_destroy_cmds`, `vmw_view_cotables`, and `vmw_so_cotables`.

## Control flow
View add validates id/type, copies the define command, references context/surface/cotable resources, initializes a command-buffer-managed resource, and links it into cotable and surface lists. Commit notification updates committed state when add/delete commands reach the device. Remove looks up the keyed resource and schedules deletion. Cotable or surface teardown walks the associated view lists, destroys device state if committed, removes bindings, unlinks lists, and drops references.

## Dependencies
Depends on vmwgfx BO/driver/resource-private headers, `vmwgfx_so.h`, binding helpers, command-buffer resource management, RCU freeing, SVGA3D view command IDs, and cotable type definitions.

## Integration points
Used by execbuf validation for DX view define/remove commands and by surface/cotable destruction paths to prevent views from outliving their dependencies. Context binding restoration also depends on view tracking.

## Risks
The code intentionally uses non-refcounted context pointers but refcounted surface/cotable pointers, so lifetime assumptions are subtle. List operations are protected by `binding_mutex`; missing that lock can race committed state or list teardown.

## Test/build signals
Build coverage is vmwgfx DX support. Runtime signals include successful SRV/RTV/DSV/UAV define/remove command buffers, clean surface eviction with dependent view destruction, and no device errors from stale views.
