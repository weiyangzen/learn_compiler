# Research: sources/linux/fs/overlayfs/export.c

## Purpose

This file implements overlayfs exportfs/NFS file-handle support. It decides whether overlay file handles should encode upper or lower real file handles, makes lower directory handles decodable by copying up connectable ancestors when needed, decodes handles back to overlay dentries, and provides export operation tables.

## Important APIs/Data Structures

- `ovl_encode_fh()` is the exportfs encode callback.
- `ovl_fh_to_dentry()` decodes an overlay file handle to an overlay dentry.
- `ovl_check_encode_origin()` decides upper versus lower/origin handle encoding.
- `ovl_connect_layer()` ensures a lower-layer directory ancestry is connectable for later decode.
- `ovl_obtain_alias()` creates disconnected overlay aliases for non-directory real dentries.
- `ovl_lookup_real()`, `ovl_lookup_real_ancestor()`, and `ovl_lookup_real_one()` reconnect real dentries to overlay dentries.
- `ovl_upper_fh_to_d()` and `ovl_lower_fh_to_d()` decode upper and lower/origin handles respectively.
- `ovl_export_operations` and `ovl_export_fid_operations` expose export callbacks.

## Control Flow

Encoding starts with `ovl_check_encode_origin()`. Pure upper and some non-indexed upper objects encode upper handles. Indexed, non-upper, and origin-sensitive objects encode lower handles. For decodable lower directory handles, `ovl_connect_layer()` may copy up an ancestor so future decode can find an indexed or connected overlay ancestor. `ovl_dentry_to_fid()` then encodes the selected real inode with `ovl_encode_real_fh()`.

Decoding validates and possibly realigns the handle, checks length, chooses upper or lower decode from the path-upper flag, decodes the real handle, and then obtains an overlay dentry. Lower decode first tries inode-cache lookup by origin, then index lookup, then connected directory lookup or disconnected non-directory alias creation. Parent handle decode is intentionally rejected, and warnings tell users to export with `no_subtree_check`.

## Dependencies

The file depends on Linux exportfs, mount, credentials, namei, xattr, and dcache helpers. It uses overlayfs file-handle encoding from `copy_up.c`, copy-up for encode-time connectability, origin/index helpers, lower stack/layer metadata, inode lookup, dentry allocation, and real-dentry path lookup helpers.

## Integration Points

`copy_up.c` stores origin and upper file handles that this file decodes through index/origin paths. `dir.c` redirect and index behavior determines whether lower directory handles remain connectable. `inode.c` supplies inode lookup and identity verification used by decode. `super.c` or mount setup can choose between full export operations and fid-only encoding depending on NFS export configuration.

## Risks

File-handle stability depends on correct indexing, origin xattrs, redirect handling, and lower filesystem export support. Decode races with underlying rename are handled through name snapshots and restart logic, but can still return stale or cross-device errors. The file explicitly does not support connectable parent file handles, so subtree-check exports are unsuitable. Encode-time copy-up can fail and changes filesystem state just to make future decode possible.

## Test/Build Signals

Runtime signals include encoding handles for pure upper, indexed upper, non-upper files, and merge directories; decoding handles before and after copy-up; NFS export with `no_subtree_check`; stale-handle behavior after removal; lower directory decode through index; and warning paths for unsupported parent handles. Build signals include exportfs support and correct overlay file-handle structure definitions.
