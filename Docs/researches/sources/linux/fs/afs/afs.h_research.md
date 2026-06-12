# Research: sources/linux/fs/afs/afs.h

## Purpose
Defines common AFS protocol constants and core wire-facing data structures for file IDs, callbacks, volumes, ACL masks, file status, status/callback bundles, volume sync/status, and UUID XDR encoding.

## Important APIs/data structures
- Limits such as `AFS_MAXCELLNAME`, `AFS_MAXVOLNAME`, `AFSNAMEMAX`, and `AFSPATHMAX`.
- `afs_volid_t`, `afs_vnodeid_t`, and `afs_dataversion_t` scalar protocol types.
- `struct afs_fid` identifies a file by volume, vnode, high vnode bits, and unique id.
- `struct afs_callback`, `struct afs_callback_break`, and `AFSCBMAX` model callback promises/breaks.
- `struct afs_file_status`, `struct afs_status_cb`, `struct afs_volsync`, and `struct afs_volume_status` model server-returned metadata.
- ACL masks such as `AFS_ACE_READ`, `AFS_ACE_WRITE`, and user-defined bits.

## Control flow
No executable flow. The header centralizes types and constants used by XDR marshalling/unmarshalling and internal state transitions.

## Dependencies
Includes `<linux/in.h>` for network address types and relies on kernel fixed-width/time/mode types through includers.

## Integration points
Included throughout the AFS client. In this subset, callback service code fills `afs_callback_break`, callback invalidation uses `afs_fid`, and protocol headers reference service-level types.

## Risks
Changing limits or struct field widths changes protocol compatibility and memory layout expectations. Some fields are commented out, suggesting a reduced local representation of callback details; code must not assume unavailable callback type/version fields.

## Test/build signals
Compile coverage comes from the full AFS client. Runtime signals include correct decoding of callback FIDs, status records, ACL masks, and volume status data by client/server RPC paths.
