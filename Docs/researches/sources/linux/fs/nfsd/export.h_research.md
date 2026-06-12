# Research: sources/linux/fs/nfsd/export.h

## Purpose
`export.h` declares NFSD export cache objects, export option helpers, per-export statistics, and the lookup/access APIs used by filehandle verification and request processing.

## Important APIs/Data Structures
- `struct svc_export` represents a configured export, including client domain, flags, fsid, path, anonymous credentials, UUID, NFSv4 fs locations, security flavors, pNFS layout metadata, transport-security modes, and stats.
- `struct svc_expkey` maps a client plus fsid fragment to a path used to find the corresponding `svc_export`.
- `struct nfsd4_fs_locations` and `struct nfsd4_fs_location` model NFSv4 referral/migration locations.
- `struct exp_flavor_info` stores ordered RPC auth pseudoflavors and per-flavor export flags.
- `struct export_stats` contains start time and per-CPU counters for stale filehandles and read/write I/O.
- Public helpers include `rqst_exp_get_by_name()`, `rqst_exp_find()`, `rqst_exp_parent()`, `rqst_find_fsidzero_export()`, `exp_rootfh()`, `exp_pseudoroot()`, and access checks.

## Control Flow
This header has no runtime control flow. It establishes the object layout and reference helpers used by `export.c` and other NFSD modules. `exp_get()` increments a cache object reference, while `exp_put()` drops it through the export object's cache detail.

## Dependencies
- SunRPC cache infrastructure for `struct cache_head` and cache reference management.
- Per-CPU counters and workqueue/RCU work support for stats and deferred release.
- UAPI export flags from `<uapi/linux/nfsd/export.h>` and NFSv4 constants from `<linux/nfs4.h>`.

## Integration Points
- Included by NFSD filehandle, VFS, NFSv3/NFSv4, and export implementation code needing export lookup or policy checks.
- `nfsd_net` stores per-namespace cache instances that contain these objects.
- pNFS layout code reads `ex_layout_types` and `ex_devid_map`.

## Risks
- `svc_export` and `svc_expkey` are cache objects with embedded lifetime state; callers must use `exp_get()`/`exp_put()` or cache APIs consistently.
- `MAX_SECINFO_LIST`, `MAX_FS_LOCATIONS`, and `EX_UUID_LEN` are protocol-facing limits; changing them can affect user-space export parsing and NFSv4 replies.
- Export flags macros directly inspect `ex_flags`, so callers must ensure they hold a valid export reference.

## Test/Build Signals
- Compile failures in users of this header are the primary signal for layout/API drift.
- Runtime coverage comes from export cache parsing, NFSv4 pseudoroot, security flavor negotiation, and pNFS layout setup.
