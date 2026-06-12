# Research: sources/linux/include/drm/drm_lease.h

## Purpose
`drm_lease.h` declares DRM leasing APIs. Leasing lets a DRM master delegate a subset of modeset objects to another file/master, commonly for VR or direct-display clients.

## Important APIs/Data Structures
- `drm_lease_owner()` resolves a lessee master back to its owning master.
- `drm_lease_destroy()` tears down a lessee.
- `drm_lease_held()` and `_drm_lease_held()` test whether a DRM file has access to an object ID.
- `drm_lease_revoke()` revokes leases from a master.
- `drm_lease_filter_crtcs()` filters a CRTC bitmask according to a file's lease.
- Ioctl handlers cover create lease, list lessees, get lease contents, and revoke lease.

## Control Flow
Lease management is driven by DRM ioctl handlers. A master creates a lease for selected object IDs; later object access checks call `drm_lease_held()` or filter CRTC masks before exposing or using resources. Destroy/revoke paths tear down lessee state and remove delegated access.

## Dependencies
The header includes Linux integer types and forward-declares `drm_file`, `drm_device`, and `drm_master`.

## Integration Points
It integrates with DRM master authentication, modeset object lookup, ioctl dispatch, and object-level lease checks such as those declared in `drm_mode_object.h`. KMS operations that expose or operate on CRTCs/connectors/planes must honor lease filtering.

## Risks
Lease checks are security-sensitive: missing a `drm_lease_held()` check can allow a lessee to access objects outside its lease, while overly strict filtering can break legitimate leased display paths. Revoke/destroy paths need to coordinate with file/master lifetimes.

## Test/Build Signals
Build signals are simple because this is a declaration-only header. Behavioral tests should cover lease creation/list/get/revoke ioctls, owner resolution, object access rejection outside a lease, CRTC mask filtering, and lifetime cleanup when lessee files close.
