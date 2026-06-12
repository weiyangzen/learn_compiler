# Research: sources/linux/fs/overlayfs/namei.c

## Purpose
`namei.c` implements overlayfs pathname lookup, redirect following, lower/upper composition, origin/index verification, file-handle decode helpers, lazy lowerdata lookup, and `d_splice_alias()` handoff for newly resolved overlay dentries.

## Important APIs/Data Structures
Important APIs include `ovl_lookup()`, `ovl_lower_positive()`, `ovl_path_next()`, `ovl_verify_lowerdata()`, `ovl_check_fb_len()`, `ovl_decode_real_fh()`, `ovl_check_origin_fh()`, `ovl_verify_origin_xattr()`, `ovl_lookup_index()`, `ovl_get_index_fh()`, and `ovl_verify_index()`. Local state is centered on `struct ovl_lookup_data`, which tracks current layer, redirected name, opacity, metacopy state, xwhiteout markers, and stop/last conditions. `struct ovl_lookup_ctx` accumulates the resolved upper dentry, lower stack, origin path, index dentry, resulting inode, and ownership of temporary references.

## Control Flow
`ovl_lookup()` validates name length, switches to mounter credentials, and delegates to `ovl_lookup_layers()`. Lookup first probes the upper parent, records upper redirect/metacopy/origin data, then walks lower layers with `ovl_lookup_layer()` and `ovl_lookup_single()`. Whiteouts, opaque directories, redirect xattrs, metacopy xattrs, traps, and casefold consistency can stop or reshape the search. Verified origins may trigger index lookup; resolved upper/lower paths are packed into an `ovl_entry` and passed to `ovl_get_inode()`. On success the dentry is spliced to the inode; on failure all temporary dentries, stacks, redirects, and index references are released.

## Dependencies
The file depends on VFS lookup helpers, exportfs file-handle decode, xattr helpers from `overlayfs.h`/`util.c`, inode creation from overlayfs inode code, copy-up origin encoding from copy-up code, fs-verity validation helpers, mount idmaps, and layer metadata from `ovl_entry.h`.

## Integration Points
`super.c` uses lookup-related helpers for root/index setup and exposes `ovl_dentry_operations` that eventually drive lookup. `readdir.c` uses `ovl_path_next()` to merge directory layers. `export.c` and index cleanup use file-handle and index lookup helpers. Copy-up and nlink code rely on origin/index names produced here to preserve hardlink and NFS export semantics.

## Risks
Redirect following is security-sensitive because it can expose lower paths without ordinary symlink-style permission checks; `ovl_check_follow_redirect()` gates it on mount options. Metacopy files must have valid lower data and optional verity digest validation, or lookup can create stale or unsafe data aliases. Index verification must distinguish stale, orphan, whiteout, and malformed entries. Reference cleanup is subtle because upper, lower, origin, stack, index, and redirect ownership changes through many paths.

## Test/Build Signals
Build coverage should include overlayfs with and without index, metacopy, redirect, NFS export, data-only lower layers, userxattr, Unicode casefold, and fs-verity. Runtime tests should cover whiteouts, opaque directories, absolute/relative redirects, metacopy lowerdata lazy lookup, stale index entries, lower hardlinks, file-handle decode, and negative lower lookups.
