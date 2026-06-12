# Research: sources/linux/include/drm/drm_atomic_state_helper.h

## Purpose
This header declares default reset, duplicate, and destroy helpers for the atomic state objects attached to CRTCs, planes, connectors, private objects, and bridges. It centralizes common state lifecycle behavior so drivers that do not need custom state subclasses can use consistent core implementations.

## Important APIs/data structures
- CRTC helpers reset, duplicate, and destroy `struct drm_crtc_state`.
- Plane helpers reset, duplicate, and destroy `struct drm_plane_state`.
- Connector helpers reset, duplicate, destroy, and provide TV-specific reset/check/margin reset behavior for `struct drm_connector_state`.
- Private object helpers initialize newly created or duplicated `struct drm_private_state`.
- Bridge helpers duplicate, destroy, and reset `struct drm_bridge_state`.
- Double-underscore variants usually initialize or copy caller-provided storage, while non-underscore variants allocate or operate through object hooks.

## Control flow
When mode config reset runs, object reset helpers establish default off or current hardware state. During atomic state assembly, duplicate helpers copy current state into a transaction-owned state object. After commit or abort, destroy helpers release resources referenced by duplicated state. TV connector check/reset helpers keep legacy TV margin and mode properties coherent with atomic connector state.

## Dependencies
The header forward declares all object and state types it touches and includes only `linux/types.h`. Implementations live elsewhere and depend on DRM core object definitions, connector TV fields, bridge atomic state, and private object state APIs from `drm_atomic.h`.

## Integration points
Driver atomic vtables commonly point directly at these helpers when they use the base state structs. Drivers with subclassed state call the double-underscore helpers inside their custom duplicate/reset/destroy routines to preserve core fields before handling private fields.

## Risks
Drivers that subclass state must preserve reference-counted members and release them in matching destroy callbacks. Calling duplicate before state has been initialized is invalid. Missing TV reset/check handling can leave userspace TV connector properties inconsistent with hardware assumptions.

## Test/build signals
Compile signals come from drivers wiring these helpers into connector, CRTC, plane, private object, and bridge funcs. Runtime signals include successful mode config reset, atomic state duplication, suspend/resume duplication, TV connector property tests, and leak checks around aborted atomic commits.
