# Research: sources/linux/fs/nfs_common/common.c

## Purpose
This file provides shared translation between NFS protocol status codes and Linux errno values. It covers NFSv2/v3 statuses, NFSv4 statuses, and errno-to-NFSv4 mappings used by LOCALIO.

## Important APIs/data structures
- `nfs_stat_to_errno` maps `enum nfs_stat` to negative errno for NFSv2/v3.
- `nfs4_stat_to_errno` maps NFSv4 status values to negative errno or preserves recoverable v4 codes as `-stat`.
- `nfs_localio_errno_to_nfs4_stat` maps local errno values back to NFSv4 status codes for LOCALIO.
- Static mapping tables are `nfs_errtbl`, `nfs4_errtbl_common`, `nfs4_errtbl`, and `nfs4_errtbl_localio`.

## Control flow
Each exported function linearly scans the relevant mapping tables. NFSv4 first checks common errors, then specialized mappings, then rejects out-of-range server statuses as `-EREMOTEIO`; otherwise it returns `-stat` so recovery code can handle unconverted v4 errors. LOCALIO reverses the direction by scanning common errno mappings first, then LOCALIO-specific mappings, and falling back to `NFS4ERR_SERVERFAULT`.

## Dependencies
The file depends on NFS protocol constants from `linux/nfs_common.h` and `linux/nfs4.h`, Linux errno definitions, and module export support.

## Integration points
Both NFS client and NFSD XDR/procedure layers use these helpers when converting wire status to local errors. LOCALIO uses the reverse mapping when bypassing RPC but still needing protocol-consistent error results.

## Risks
Mapping choices affect client-visible semantics and retry/recovery behavior. Unknown NFSv4 statuses in the v4 recovery range intentionally remain distinguishable, while unknown out-of-range statuses collapse to remote I/O error. LOCALIO mappings deliberately differ from generic v4 mappings for errors such as `-EAGAIN`, `-EREMOTEIO`, and stale-file conditions.

## Test/build signals
Build signal is availability of exported symbols when `CONFIG_NFS_COMMON` is enabled. Unit-style validation can table-test representative NFSv2/v3, NFSv4, unknown v4, and LOCALIO reverse mappings. Runtime signals include correct errno from failed RPC operations and correct NFSv4 status from LOCALIO failures.
