# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cotable.c

## Purpose
`vmwgfx_cotable.c` treats DX context object tables as vmwgfx resources backed by MOBs. It manages cotable sizing, binding, scrubbing, readback, resizing, and tracking of resources whose device objects live in cotables.

## Important APIs/Data Structures
- `struct vmw_cotable` derives from `vmw_resource` and stores owning context, readback size, highest seen entry, cotable type, scrub state, and active resource list.
- `struct vmw_cotable_info` records initial-entry sizing, entry size, and optional unbind/scrub callback per cotable type.
- `co_info[]` defines sizing and cleanup behavior for RT/DS/SR views, shaders, stream-output, UAV views, and state-object tables.
- `vmw_cotable_scrub_order[]` defines the order used when a DX context scrubs all cotables.
- Public APIs include `vmw_cotable_alloc()`, `vmw_cotable_scrub()`, `vmw_cotable_notify()`, and `vmw_cotable_add_resource()`.

## Control Flow
Allocation initializes a guest-memory resource with an initial MOB size derived from cotable entry size and minimum entries, marks it scrubbed, and associates it with the owning context. Validation calls create, which either unscrubs an attached cotable or grows the backing MOB if `seen_entries` requires more space. Scrub optionally invokes type-specific resource unbind callbacks, optionally emits readback, then binds the cotable to an invalid MOB and marks it scrubbed. Resize reads back old contents, allocates and reserves a larger pinned MOB, copies old pages into the new MOB, switches the resource backing, emits an unscrub bind to the new MOB, and releases the old MOB.

## Dependencies
The file depends on vmwgfx BO, driver, MKS stat, resource-private, and stream-output headers, TTM placement/kmap/wait APIs, command reservation macros, fence helpers, and DX cotable SVGA command structures.

## Integration Points
DX context initialization allocates cotables through `vmw_cotable_alloc()`. `vmw_dx_context_scrub_cotables()` calls `vmw_cotable_scrub()` in the declared order before context unbind. View, shader, and stream-output resources add themselves to cotable resource lists and provide unbind callbacks through `co_info`.

## Risks
Resize has a critical no-fail zone after switching hardware to a new backing MOB; failures before that point must restore old state. Scrub without full unbind has restrictions: callers must unscrub before GPU use and fully unbind before CPU use or destruction. `seen_entries` drives growth and must be updated for valid IDs only. The source snapshot includes duplicated declarations/returns, which are build-review signals.

## Test/Build Signals
Tests should cover initial sizing for every cotable type, notify-driven growth, scrub with and without readback, unscrub on validation, resize content copy, invalid cotable IDs, resource-list callbacks, and context-wide scrub order. Build requires DX cotable structs, MKS stat macros, and helper callbacks for views, shaders, and stream-output.
