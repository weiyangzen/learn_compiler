# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_resource_priv.h

## Purpose
Defines the private resource abstraction shared by vmwgfx resource implementations. It supplies vtables, command-buffer resource states, simple-resource helper metadata, and internal lifecycle function declarations.

## Important APIs/data structures
Important definitions are `VMW_IDA_ACC_SIZE`, `enum vmw_cmdbuf_res_state`, `struct vmw_user_resource_conv`, `struct vmw_res_func`, `struct vmw_simple_resource_func`, and `struct vmw_simple_resource`. It declares `vmw_resource_alloc_id()`, `vmw_resource_release_id()`, `vmw_resource_init()`, `vmw_simple_resource_create_ioctl()`, and `vmw_simple_resource_lookup()`.

## Control flow
Resource implementations fill a `vmw_res_func` with create/destroy/bind/unbind/dirty/clean callbacks. Generic resource code invokes those callbacks during validation, eviction, command-buffer commit notification, and dirty synchronization. Simple-resource implementations add an ioctl-oriented wrapper with initialization, hardware destroy, and handle-output callbacks.

## Dependencies
Depends on `vmwgfx_drv.h`, TTM object types, vmwgfx resource enums, and type-specific code that provides callback implementations.

## Integration points
Included by generic resource code, shader/view implementations, and simple resource helpers. It is the internal ABI between shared lifecycle management and individual vmwgfx resource classes.

## Risks
Callback contracts are implicit and strict: missing or mismatched callbacks can cause resource leaks, failed evictions, or stale dirty state. The `needs_guest_memory`, `domain`, `busy_domain`, and priority fields directly affect memory placement and eviction behavior.

## Test/build signals
Compile coverage comes from all resource implementations. Runtime signals are successful creation, lookup, validation, eviction, dirty sync, and destruction for each resource type using these vtables.
