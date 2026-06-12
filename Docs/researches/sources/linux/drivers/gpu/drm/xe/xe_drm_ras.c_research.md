# Research: sources/linux/drivers/gpu/drm/xe/xe_drm_ras.c

## Purpose
`xe_drm_ras.c` registers Xe hardware error counters with the DRM RAS framework. It creates per-severity RAS nodes and exposes per-component counters to DRM RAS queries.

## Important APIs/data structures
The exported API is `xe_drm_ras_init(struct xe_device *xe)`. Internal helpers allocate `struct xe_drm_ras_counter` arrays, assign `struct drm_ras_node` parameters, register/unregister nodes, and query correctable or uncorrectable counters.

## Control flow
Initialization allocates an array of RAS nodes with `drmm_kcalloc()`, registers one node per `DRM_XE_RAS_ERR_SEV_MAX` severity, and installs a managed cleanup action. Each node gets a PCI BDF device name, severity node name, error-counter type, component counter range, back pointer to `xe`, a freshly allocated counter array, and the proper query callback. Cleanup unregisters each node and frees both the counter array and allocated device name.

## Dependencies
The file depends on Linux bitmap/atomic support, DRM managed allocation, DRM logging, DRM RAS APIs, Xe device types, and UAPI-provided RAS component/severity names.

## Integration points
Device probe calls `xe_drm_ras_init()` after `xe->ras` is available. Hardware error reporting code can increment counters stored in `xe->ras.info[severity][component]`. External consumers query through DRM RAS nodes.

## Risks
`assign_node_params()` allocates `device_name` before allocating counters; an error after name allocation must be cleaned correctly by the caller. Query callbacks return `-ENOENT` for missing component names. The current implementation initializes counters but does not itself update them.

## Test/build signals
Build signals are successful integration with DRM RAS names and node APIs. Runtime signals include DRM RAS node registration, query callbacks returning expected zero counters, and managed unregister during driver teardown.
