# Research: sources/linux/fs/ceph/ioctl.c

## Purpose
- Implements CephFS ioctl handling for file/directory layout inspection and changes, file data-location lookup, lazy/synchronous I/O policy toggles, and fscrypt policy/key operations.
- Bridges user ABI structs from `ioctl.h` and standard fscrypt ioctls to MDS, OSD-map, capability, and file-private CephFS state.

## Important APIs/Data Structures
- Main dispatch entry point is `ceph_ioctl`.
- Layout helpers include `ceph_ioctl_get_layout`, `ceph_ioctl_set_layout`, `ceph_ioctl_set_layout_policy`, and `__validate_layout`.
- Data-location helper is `ceph_ioctl_get_dataloc`; I/O policy helpers are `ceph_ioctl_lazyio` and `ceph_ioctl_syncio`; fscrypt helpers are `vet_mds_for_fscrypt` and `ceph_set_encryption_policy`.
- Key structs are `struct ceph_ioctl_layout`, `struct ceph_ioctl_dataloc`, `struct ceph_inode_info`, `struct ceph_file_info`, `struct ceph_mds_client`, `struct ceph_mds_request`, `struct ceph_osd_client`, `struct ceph_object_locator`, and stack OID storage from `CEPH_DEFINE_OID_ONSTACK`.

## Control Flow
- `ceph_ioctl` logs the command name, switches on Ceph-specific and fscrypt ioctl numbers, and returns `-ENOTTY` for unknown commands.
- Get-layout path refreshes layout caps through `ceph_do_getattr`, copies the cached inode layout to the ABI struct, and returns it to userspace.
- Set-layout paths copy ABI input, validate page-aligned striping and data-pool membership, build an MDS `SETLAYOUT` or `SETDIRLAYOUT` request, attach the inode and cap count, and submit synchronously.
- Data-location path copies user input, calculates object number and object offset from the file layout, derives object name and placement group, selects the acting primary OSD, copies its address if available, and returns the populated ABI struct.
- Lazy I/O marks the open file mode as `CEPH_FILE_MODE_LAZY`, increments per-mode counters, touches fmode state, and triggers cap checks; sync I/O sets `CEPH_F_SYNC` in file-private flags.
- Fscrypt ioctl paths first vet MDS feature support for alternate names where required, then delegate to fscrypt helpers; setting policy also rejects striped encrypted directories and temporarily acquires shared file caps for reliable empty-directory checks.

## Dependencies
- User-copy APIs `copy_from_user` and `copy_to_user`, Linux ioctl numbers, socket address storage, and fscrypt ioctl helpers.
- CephFS MDS request APIs, capability helpers, layout conversion state, OSD-map helpers, object locator/PG mapping helpers, and string lifetime handling for pool namespaces.
- Command definitions and ABI structs from `ioctl.h`.

## Integration Points
- User-facing ABI surface is exposed through file operations that call `ceph_ioctl`.
- Layout changes integrate with the MDS and may drop cached file shared/exclusive caps to force later refreshes.
- Data-location lookup integrates file layout math with the OSD client lock and current OSD map.
- Lazy/sync modes alter per-open `struct ceph_file_info` and inode open-mode accounting used by capability and I/O selection logic.
- Fscrypt policy/key commands integrate generic fscrypt ioctls with CephFS feature negotiation and cap acquisition.

## Risks
- Layout validation must reject misaligned or invalid-pool layouts; accepting bad values would create unusable object striping or MDS errors.
- `CEPH_IOC_SET_LAYOUT_POLICY` and `CEPH_IOC_SYNCIO` both use command number 5 with different ioctl direction encodings, so dispatch correctness depends on full encoded ioctl values.
- Data-location answers are snapshots of the current OSD map; placement can change after the ioctl returns.
- Fscrypt support is gated by observed MDS session features; mixed or missing sessions may cause conservative `-EOPNOTSUPP` behavior.
- Lazy I/O relaxes cache consistency by design, so callers must understand the semantic tradeoff.

## Test/Build Signals
- Compile coverage requires CephFS MDS/OSD helpers, fscrypt enabled stubs or implementations, and ABI definitions from `ioctl.h`.
- Runtime signals include `CEPH_IOC_GET_LAYOUT`, `SET_LAYOUT`, `SET_LAYOUT_POLICY`, `GET_DATALOC`, `LAZYIO`, `SYNCIO`, and standard fscrypt ioctl tests against mounted CephFS.
- Error-path signals include `-EFAULT` on bad userspace pointers, `-EINVAL` on invalid layouts or striped encryption policy, `-EOPNOTSUPP` without fscrypt-capable MDS features, and `-ENOTTY` for unsupported commands.
