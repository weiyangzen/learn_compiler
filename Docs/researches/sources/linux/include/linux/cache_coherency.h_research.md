# Research: sources/linux/include/linux/cache_coherency.h

## Purpose
Declares a device-driver-facing framework for registering cache coherency maintenance operations, especially writeback/invalidate and completion hooks.

## Important APIs/Data Structures
`struct cc_inval_params` carries physical address and size. `struct cache_coherency_ops` provides `wbinv` and `done` callbacks. `struct cache_coherency_ops_inst` embeds a kref, list node, and ops pointer. Allocation, register, unregister, and put helpers manage instances.

## Control Flow
Drivers allocate an ops instance, register it, serve cache maintenance callbacks, unregister it, and release references through `cache_coherency_ops_instance_put()`.

## Dependencies
Includes list, kref, and type headers.

## Integration Points
Integrates platform-specific cache maintenance engines with generic users that need physical-range writeback/invalidate services.

## Risks
The allocation macro asserts the embedded instance is the first member; violating this layout fails build. Incorrect physical ranges or missing `done()` handling can leave devices incoherent.

## Test/Build Signals
Compile-time static assertions validate driver wrapper layout. Runtime tests should cover registration lifetime, wbinv requests, done callbacks, and reference release.
