# Research: sources/linux/fs/nfsd/pnfs.h

## Purpose
`pnfs.h` declares NFSD pNFS layout interfaces and no-op fallbacks. It provides the shared contract between NFSv4 operation handling, layout state management, and layout-type-specific backends such as block, SCSI, and flexfile layouts.

## Important APIs/Data Structures
- `MAX_FENCE_DELAY` caps exponential backoff for pNFS fencing retries.
- `struct nfsd4_deviceid_map` maps a generated device id index to fsid type and fsid words.
- `struct nfsd4_layout_ops` is the backend vtable for device info, layoutget, layoutcommit, recall behavior, and client fencing.
- `nfsd4_layout_ops[]` indexes available layout operations; optional externs expose `bl_layout_ops`, `scsi_layout_ops`, and `ff_layout_ops`.
- State helpers include `nfsd4_preprocess_layout_stateid`, `nfsd4_insert_layout`, file/client layout returns, `nfsd4_set_deviceid`, and `nfsd4_find_devid_map`.
- pNFS lifecycle and cleanup helpers include `nfsd4_setup_layout_type`, `nfsd4_return_all_client_layouts`, `nfsd4_return_all_file_layouts`, `nfsd4_close_layout`, `nfsd4_init_pnfs`, and `nfsd4_exit_pnfs`.

## Control Flow
When NFSv4 is enabled, operation handlers can preprocess or create layout stateids, call a layout backend to produce device/layout data, insert layout records, and return layouts at file or client scope. Server/module startup and shutdown call pNFS init/exit hooks. Export setup calls `nfsd4_setup_layout_type` so each export advertises the correct layout behavior.

When `CONFIG_NFSD_PNFS` is disabled, lifecycle and cleanup APIs compile as no-ops and init returns success, allowing shared service startup code to call pNFS hooks unconditionally.

## Dependencies
- Only active under `CONFIG_NFSD_V4` for most declarations.
- Depends on exportfs, NFSD export declarations, `state.h`, and NFSv4 XDR operation structures from `xdr4.h`.
- Optional backend symbols depend on block, SCSI, and flexfile layout configuration.

## Integration Points
- `nfsctl.c` module init/exit calls `nfsd4_init_pnfs` and `nfsd4_exit_pnfs`.
- NFSv4 state structs in `state.h` include layout state lists, recalls, fencing work, and per-client layout tracking.
- Export setup code uses `nfsd4_setup_layout_type` to associate exports with supported layout types.

## Risks
- Backend vtable callbacks cross storage, NFS state, XDR, and fencing boundaries; incorrect callback behavior can leak layouts or allow unsafe client I/O after recall.
- Deviceid generation must remain stable enough for clients but unique enough across exports/devices.
- No-op fallbacks must not leave callers assuming pNFS state exists when the feature is disabled.

## Test/Build Signals
- Build matrix should include `CONFIG_NFSD_V4` without pNFS, with pNFS but no specific backend, and with each layout backend.
- Runtime tests should cover layoutget/layoutreturn/layoutcommit, client/file-wide recall, fencing retry backoff, and module init/exit cleanup.
