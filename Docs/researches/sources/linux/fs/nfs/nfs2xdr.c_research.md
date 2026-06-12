# Research: sources/linux/fs/nfs/nfs2xdr.c

## Purpose
`nfs2xdr.c` implements XDR encoding and decoding for NFSv2 client RPCs. It translates Linux/NFS in-memory request and result structures into protocol wire format and defines the NFSv2 RPC procedure table.

## Important APIs/Data Structures
- Size macros such as `NFS_fhandle_sz`, `NFS_readargs_sz`, and `NFS_attrstat_sz` declare XDR buffer estimates.
- Encoders cover filehandles, sattrs, directory operands, read/readlink/write/create/remove/rename/link/symlink/readdir arguments.
- Decoders cover status, filehandles, file attributes, directory operation results, read/readlink/write results, readdir entries, and statfs.
- `nfs2_decode_dirent()` is exported through `internal.h`.
- `nfs_procedures[]` and `nfs_version2` publish the NFSv2 RPC interface.

## Control Flow
Each RPC procinfo entry maps an NFSv2 operation to an argument encoder and result decoder. Encoders reserve XDR stream space and copy fixed/opaque data or attach pages for variable data. Decoders first read protocol status, convert it through `nfs_stat_to_errno()`, and then parse operation-specific payloads only on success. Directory decode validates entry layout and updates `struct nfs_entry`.

## Dependencies
The file depends on XDR stream helpers, NFSv2 constants, NFS filehandle/fattr/result structures, user namespace helpers for ids, and generic NFS status translation. It is referenced by `internal.h` and wired into `nfs2super.c`.

## Integration Points
NFSv2 procedure stubs use `nfs_procedures[]` through the RPC client. `nfs_version2` is the RPC version pointer in the NFSv2 subversion registration. Readdir consumers use `nfs2_decode_dirent()` via the version operation table.

## Risks
Wire-format code is sensitive to size macros, alignment, page attachment, and bounds checks. Returning `-EIO` on malformed XDR protects the client but can hide server-specific protocol defects. Attribute decode must preserve correct ids, times, file sizes, and mode/type mappings for cache consistency.

## Test/Build Signals
Build signals include `nfs_version2` and `nfs_procedures` resolving for the v2 module. Runtime signals include successful NFSv2 getattr/lookup/read/write/readdir/statfs operations, malformed reply handling, large directory reads, symlink page decoding, and correct errno mapping from server status values.
