# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_simple_resource.c

## Purpose
Provides a generic ioctl helper for vmwgfx resource types whose user-visible object is a simple wrapper around `struct vmw_resource` plus fixed type-specific data.

## Important APIs/data structures
The main wrapper is `vmw_user_simple_resource`, containing a TTM base object and flexible `vmw_simple_resource`. Public APIs are `vmw_simple_resource_create_ioctl()` and `vmw_simple_resource_lookup()`. Internal helpers include `vmw_simple_resource_init()`, `vmw_simple_resource_free()`, and `vmw_simple_resource_base_release()`.

## Control flow
Create allocates a combined user/base/resource object sized by the type's `vmw_simple_resource_func`, initializes the generic resource, runs the type-specific init callback, registers a TTM base object, writes the handle back through `set_arg_handle`, and drops the local resource reference. Lookup resolves a TTM handle, verifies the expected object type, references the embedded resource, and releases the temporary base-object reference.

## Dependencies
Depends on vmwgfx driver types, private resource helpers, TTM base-object infrastructure, and type-specific `vmw_simple_resource_func` implementations.

## Integration points
Used by resource classes that do not need custom user-object allocation logic but still need vmwgfx resource lifecycle integration and TTM handle lookup.

## Risks
The flexible-size allocation requires `func->size` to match the actual derived data and nothing may be placed after the `simple` member. Error unwinding depends on resource references and TTM base object release callbacks being balanced.

## Test/build signals
Build coverage comes from simple resource users. Runtime signals include successful create ioctl handle return, lookup type rejection for wrong handles, and correct cleanup when user handles are closed.
