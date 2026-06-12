# Research: sources/linux/fs/nfs/filelayout/filelayout.h

## Purpose
`filelayout.h` defines shared structures, constants, inline accessors, and cross-file prototypes for the NFSv4.1 pNFS files layout driver.

## Important APIs and Data Structures
The header defines maximum stripe and multipath counts: `NFS4_PNFS_MAX_STRIPE_CNT` and `NFS4_PNFS_MAX_MULTI_CNT`. `enum stripetype4` names sparse and dense striping modes.

`struct nfs4_file_layout_dsaddr` represents decoded GETDEVICEINFO data: deviceid node, stripe count, compact `u8` stripe-index table, data-server count, and flexible array of `struct nfs4_pnfs_ds *`. `struct nfs4_filelayout_segment` represents one layout segment, including generic pNFS header, stripe type, commit-through-MDS flag, stripe unit, first stripe index, pattern offset, deviceid, referenced `dsaddr`, filehandle count, and filehandle array. `struct nfs4_filelayout` wraps a generic layout header and DS commit info.

Inline helpers convert generic pNFS objects to file-layout-specific containers and test deviceid invalid state. Prototypes expose DS filehandle selection, stripe index calculations, DS preparation, deviceid allocation/reference/freeing, and unavailable-device tests.

## Control Flow
The header itself has no runtime control flow, but its accessors define how `filelayout.c` and `filelayoutdev.c` navigate from generic pNFS layout objects to file-layout-specific state. The prototypes split responsibilities: `filelayout.c` handles layout driver behavior, while `filelayoutdev.c` handles decoded device data and DS connection/mapping.

## Dependencies
The header includes `../pnfs.h` for generic pNFS structures and helper types. It also depends on NFSv4 deviceid, filehandle, server, and data-server types declared by surrounding NFS headers included in translation units.

## Integration Points
Both `filelayout.c` and `filelayoutdev.c` include this file. The pNFS core sees only generic `pnfs_layout_segment` and `pnfs_layout_hdr` pointers; this header provides the type-safe conversions the layout driver needs. Constants here bound allocation and XDR validation in device and layout decode paths.

## Risks
The stripe-index table stores on-wire `u32` values in `u8`, so the maximum multipath count must remain at or below 256. Container conversion helpers assume the generic header is embedded at the declared offset in each structure. Any mismatch between constants and decode validation can lead to truncation, over-allocation, or rejected valid layouts.

## Test and Build Signals
Successful compilation of `filelayout.c` and `filelayoutdev.c` is the primary build signal. Runtime validation comes indirectly from file-layout tests that exercise sparse/dense striping, maximum stripe counts, multipath list limits, and deviceid invalid/unavailable handling.
