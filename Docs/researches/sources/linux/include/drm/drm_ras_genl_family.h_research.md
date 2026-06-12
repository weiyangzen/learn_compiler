# Research: sources/linux/include/drm/drm_ras_genl_family.h

## Purpose
`drm_ras_genl_family.h` declares registration hooks for the DRM RAS generic netlink family.

## Important APIs/Data Structures
The only APIs are `drm_ras_genl_family_register()` and `drm_ras_genl_family_unregister()`. When `CONFIG_DRM_RAS` is disabled, inline stubs return success or do nothing.

## Control Flow
The DRM RAS core registers the netlink family during initialization and unregisters it during teardown. The header does not define family attributes or commands; it exposes only lifecycle entry points.

## Dependencies
The header depends on the `CONFIG_DRM_RAS` build option and otherwise has no visible include dependencies in this file.

## Integration Points
This is the netlink-facing companion to `drm_ras.h`, providing the transport that userspace can use to query registered RAS nodes and counters.

## Risks
Stubbed registration success in disabled builds means callers must rely on configuration or higher-level feature availability for behavior. Mismatched register/unregister ordering can leave user-facing netlink state inconsistent.

## Test/Build Signals
Compile both enabled and disabled configurations. Runtime tests should verify family registration, unregister cleanup, and query behavior through the DRM RAS netlink path when enabled.
