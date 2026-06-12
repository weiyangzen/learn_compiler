# Research: sources/linux/fs/nfs/nfs40.h

## Purpose
`nfs40.h` declares NFSv4.0-specific client and minor-version operation hooks. It separates v4.0 initialization, shutdown, callback-path recovery, and trunking discovery from the generic NFSv4 code.

## Important APIs/Data Structures
- `nfs40_shutdown_client()` releases v4.0 client resources.
- `nfs40_init_client()` initializes v4.0 client resources.
- `nfs40_handle_cb_pathdown()` handles callback path failure.
- `nfs_v4_0_minor_ops` is the v4.0 minor-version operations table.
- `nfs40_discover_server_trunking()` detects v4.0 server IP trunking.

## Control Flow
This header has no execution flow. Generic NFSv4 code includes it to call v4.0-specific client lifecycle, recovery, and trunking functions or to select `nfs_v4_0_minor_ops`.

## Dependencies
It relies on NFSv4 types such as `struct nfs_client`, `struct nfs4_minor_version_ops`, and credentials being visible to consumers.

## Integration Points
`nfs40client.c` implements client lifecycle, callback path handling, and trunking discovery. `nfs40proc.c` defines `nfs_v4_0_minor_ops`. Generic NFSv4 code outside this subset uses the table and function declarations.

## Risks
The prototypes must match the implementation exactly, especially because these hooks are selected by minor version. A mismatch in trunking or callback recovery declarations would break v4.0 state-management behavior.

## Test/Build Signals
Build signals include NFSv4.0 support compiling and resolving `nfs_v4_0_minor_ops`. Runtime signals include v4.0 mounts, callback path recovery after `CB_PATH_DOWN`, and server trunking discovery.
