# Research: sources/linux/fs/nfs/flexfilelayout/flexfilelayout.h

## Purpose
`flexfilelayout.h` is the private interface for the NFSv4 flexfile pNFS layout driver. It defines the layout, mirror, stripe, data-server, error, and statistics structures shared by `flexfilelayout.c` and `flexfilelayoutdev.c`, plus inline helpers for navigating those structures and prototypes for cross-file operations.

## Important APIs/data structures
Key constants include `FF_FLAGS_NO_LAYOUTCOMMIT`, `FF_FLAGS_NO_IO_THRU_MDS`, `FF_FLAGS_NO_READ_IO`, maximum mirror/stripe counts, `FF_LAYOUTSTATS_REPORT_INTERVAL`, and `FF_LAYOUTSTATS_MAXDEV`.

Important structures:

- `struct nfs4_ff_ds_version`: DS NFS version, minor version, rsize, wsize, and tight-coupling flag.
- `struct nfs4_ff_layout_ds`: deviceid-cache node plus decoded DS versions and the shared `struct nfs4_pnfs_ds`.
- `struct nfs4_ff_layout_ds_err`: queued DS I/O error range and status used for layoutreturn/layouterror.
- `struct nfs4_ff_io_stat`, `struct nfs4_ff_busy_timer`, and `struct nfs4_ff_layoutstat`: per-DS stripe statistics.
- `struct nfs4_ff_layout_ds_stripe`: one stripe within a mirror, including deviceid, efficiency, DS pointer, filehandles, stateid, credentials, local I/O state, and stats.
- `struct nfs4_ff_layout_mirror`: a mirror containing DS stripes, refcount, list node, lock, flags, and report interval.
- `struct nfs4_ff_layout_segment`: a pNFS layout segment with stripe unit, flags, and flexible mirror array.
- `struct nfs4_flexfile_layout`: the pNFS layout header plus commit info, mirror list, error list, and layoutstats timestamp.
- `struct nfs4_flexfile_layoutreturn_args`: private layoutreturn payload state.

Important inline helpers include `FF_LAYOUT_FROM_HDR()`, `FF_LAYOUT_LSEG()`, `FF_LAYOUT_MIRROR_DS()`, `FF_LAYOUT_COMP()`, `FF_LAYOUT_DEVID_NODE()`, `FF_LAYOUT_MIRROR_COUNT()`, `ff_layout_no_fallback_to_mds()`, `ff_layout_no_read_on_rw()`, and `nfs4_ff_layout_calc_dss_id()`.

## Control flow
The header does not execute control flow directly, but it defines how the driver maps pNFS generic objects into flexfile-specific objects. Layout segments use the pNFS header as their first embedded object and are recovered through `container_of()`. DS stripe selection flows through `nfs4_ff_layout_calc_dss_id()`, which divides the file offset by stripe unit and then modulo the stripe count.

The function prototypes divide work between the main layout driver and the device helper file: deviceid allocation and freeing, DS connection preparation, DS credential selection, error tracking/encoding/fetching, layout error sending, and fallback policy helpers.

## Dependencies
The header depends on `<linux/refcount.h>` and the local pNFS interface `../pnfs.h`. It also refers to NFS and SUNRPC structures declared elsewhere, including `struct nfs_server`, `struct pnfs_device`, `struct pnfs_layout_segment`, `struct pnfs_layout_hdr`, `struct nfs4_deviceid_node`, `struct nfs4_pnfs_ds`, `struct nfs_fh`, `struct xdr_stream`, and credentials.

## Integration points
This is the shared ABI between `flexfilelayout.c` and `flexfilelayoutdev.c`. Its layout structures are also shaped to integrate with the generic pNFS core through embedded `struct pnfs_layout_hdr`, `struct pnfs_layout_segment`, `struct pnfs_ds_commit_info`, and `struct nfs4_deviceid_node`.

## Risks
The flexible array `mirror_array[]` and counted fields require allocation sizes to match decoded mirror counts. Incorrect bounds checking in users of this header can lead to out-of-bounds mirror or stripe access. `FF_LAYOUT_DEVID_NODE()` assumes `dss_id` is valid for the selected mirror; callers must validate stripe selection. The header exposes RCU credential pointers and refcounted mirrors, so users must pair `get_cred_rcu()`, `put_cred()`, and mirror refcount operations correctly.

## Test/build signals
Compile signals include successful builds of both flexfile source files with pNFS enabled. Runtime signals are indirect: correct DS stripe selection, no refcount or RCU warnings, successful layoutstats/layoutreturn encoding, and no bounds warnings when decoding maximum mirror/stripe counts.
