# Research: sources/linux/include/drm/drm_auth.h

## Purpose
This internal DRM header defines authentication and master ownership state for legacy/primary DRM device nodes, including display resource leasing metadata. It models which file is current master, which clients hold auth tokens, and which leased objects belong to lessees.

## Important APIs/data structures
- `struct drm_master` holds a `kref`, parent device pointer, bus-unique string, magic authentication IDR, optional driver-private data, and leasing fields.
- Leasing state includes `lessor`, `lessee_id`, `lessee_list`, `lessees`, `leases`, and `lessee_idr`.
- Public functions include `drm_master_get()`, `drm_file_get_master()`, `drm_master_put()`, `drm_is_current_master()`, and `drm_master_create()`.

## Control flow
A DRM master object is created for a device owner, referenced by DRM files, and used to validate privileged operations. Authentication tokens are tracked in `magic_map`. Lease creation links a lessee master to a lessor and records the leased object IDR; lease destruction releases the lessor reference and removes list/IDR state.

## Dependencies
The header includes Linux `idr`, `kref`, and wait primitives and forward declares `struct drm_file`. It relies on `drm_device.master_mutex` for unique/auth fields and `drm_mode_config.idr_mutex` for leasing fields.

## Integration points
DRM file open/ioctl paths, master-set/drop operations, authentication ioctls, and leasing ioctls consume this structure. Mode object lookup paths use master/lease information to determine whether a file may access an object.

## Risks
This is legacy-sensitive and concurrency-sensitive. Incorrect reference handling can leak or prematurely free masters. Lease lists and IDRs must be updated under the documented mode-config mutex. Current-master checks are security boundaries for privileged display control.

## Test/build signals
Build signals come from DRM core auth and lease code. Runtime coverage should include master handoff, render-node isolation from primary-node master state, authentication token lifecycle, lease create/revoke, and object access denial for non-lessees.
