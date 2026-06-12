# Research: sources/linux/include/drm/drm_ras.h

## Purpose
`drm_ras.h` declares the DRM Reliability, Availability, and Serviceability node interface for exposing driver-provided error counters through DRM RAS infrastructure.

## Important APIs/Data Structures
`struct drm_ras_node` stores a dynamic node ID, device and node names, RAS node type, valid error-counter ID range, a mandatory `query_error_counter()` callback for error-counter nodes, and driver private data. APIs are `drm_ras_node_register()` and `drm_ras_node_unregister()`, with stubs when `CONFIG_DRM_RAS` is disabled.

## Control Flow
A driver fills a node and registers it. DRM RAS queries counters by iterating from `error_counter_range.first` to `.last` and calling the driver callback. The callback can return success, `-ENOENT` for unsupported sparse IDs, or other negative errors to terminate a query.

## Dependencies
The header includes `uapi/drm/drm_ras.h` for node type definitions and forward-declares `struct drm_device`. It is gated by `CONFIG_DRM_RAS`.

## Integration Points
This header connects hardware error counters to the DRM RAS core and the generic netlink family declared in `drm_ras_genl_family.h`.

## Risks
Sparse ranges must use `-ENOENT` consistently or userspace queries may fail prematurely. Driver callbacks need stable names and counter values while queries are in progress. Disabled builds return success for registration, so feature discovery cannot rely solely on return code.

## Test/Build Signals
Build coverage should include enabled and disabled RAS configurations. Runtime tests should register/unregister nodes, query contiguous and sparse counters, validate error propagation, and confirm generic netlink exposure.
