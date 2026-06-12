# Research: sources/linux/drivers/gpu/drm/drm_lease.c

## Purpose

`drm_lease.c` implements DRM display resource leasing. A DRM master that owns modeset resources can create another DRM master that controls a subset of leaseable KMS objects. This lets different userspace clients operate separate display resources while the core filters access to objects not included in a lease.

## Important APIs/Data Structures

Key exported/internal functions include `drm_lease_owner()`, `_drm_lease_held()`, `drm_lease_held()`, `drm_lease_filter_crtcs()`, `drm_lease_destroy()`, `drm_lease_revoke()`, `drm_mode_create_lease_ioctl()`, `drm_mode_list_lessees_ioctl()`, `drm_mode_get_lease_ioctl()`, and `drm_mode_revoke_lease_ioctl()`.

Leasing state is stored in `struct drm_master` fields such as `lessor`, `lessee_id`, `lessees`, `lessee_list`, `lessee_idr`, and `leases`. Lease object sets are represented as IDRs keyed by DRM mode object id; entries use a dummy non-NULL pointer `drm_lease_idr_object`.

The important ioctl structures are `struct drm_mode_create_lease`, `struct drm_mode_list_lessees`, `struct drm_mode_get_lease`, and `struct drm_mode_revoke_lease`.

## Control Flow

Lease ownership starts with `drm_lease_owner()`, which walks `master->lessor` until it reaches the owner. Lease checks either return true for owner masters or look up the object id in the lessee's `leases` IDR under `mode_config.idr_mutex`.

`drm_mode_create_lease_ioctl()` validates modeset support, flags, and the no-sublease rule. It copies requested object ids from userspace, validates and populates a temporary lease IDR, allocates a file descriptor, creates a new `drm_master`, clones the lessor file, swaps the cloned file to the lessee master, marks it master/authenticated, returns fd and lessee id, and installs the file descriptor.

`fill_object_idr()` resolves every requested id through `drm_mode_object_find()`, rejects non-lease-required object types, validates that the lease contains at least a CRTC and connector and optionally a plane, inserts ids into the lease IDR, and automatically adds primary/cursor planes for non-universal-plane clients.

`drm_lease_create()` checks every requested object exists and is not already leased, allocates a lessee id in the owner's `lessee_idr`, links the lessee under the lessor, and transfers ownership of the lease IDR. Destroy and revoke paths remove lessees from owner tracking, emit sysfs lease events, and empty lease IDRs while preserving references.

List/get/revoke ioctls iterate lessees or lease object IDRs under `mode_config.idr_mutex`, copy ids to userspace when the provided count allows, and return the total count.

## Dependencies

This file depends on Linux file descriptor allocation/cloning and usercopy helpers. DRM dependencies include auth/master handling, CRTC/KMS objects, driver feature checks, file private data, lease declarations, debug printing, `drm_crtc_internal.h`, and `drm_internal.h`.

It requires the KMS object IDR in `dev->mode_config.object_idr`, the mode-config `idr_mutex`, object reference management through `drm_mode_object_find()`/`drm_mode_object_put()`, and sysfs lease event notification through `drm_sysfs_lease_event()`.

## Integration Points

The leasing ioctls are registered in `drm_ioctl.c` as master-only mode ioctls. KMS object access checks elsewhere call `_drm_lease_held()` or `drm_lease_held()` to hide or reject resources outside a lessee's control. CRTC masks are filtered through `drm_lease_filter_crtcs()` so lessees see compact masks for visible CRTCs.

File cloning integrates lease creation with normal DRM file operations: the lessee receives a new file descriptor backed by a cloned DRM file and a new authenticated master.

## Risks

The main risks are object ownership and concurrency bugs under `mode_config.idr_mutex`. A lease must not include invalid objects, duplicate ids, objects already leased to sibling lessees, or resources not controlled by the lessor. The no-sublease rule must remain enforced because the tree-walk and activation assumptions are currently shallow.

Error unwinding is sensitive: temporary IDRs, file descriptors, cloned files, master references, and object references must be released on each failure path. Visibility filtering must not leak inaccessible KMS state to a lessee.

## Test/Build Signals

Build signals include successful linkage of lease ioctls from the core ioctl table and sysfs lease event declarations. Runtime tests should cover creating a valid lease, duplicate object ids, invalid object ids, already leased objects, lease list/get count-only behavior, revocation, lessor/lessee close ordering, automatic plane inclusion without universal planes, and access filtering through `drm_lease_held()`.
