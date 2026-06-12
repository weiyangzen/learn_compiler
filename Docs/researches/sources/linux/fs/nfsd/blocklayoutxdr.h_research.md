# Research: sources/linux/fs/nfsd/blocklayoutxdr.h

## Purpose
This header defines NFSD pNFS block/SCSI layout wire-adjacent structures and declares encode/decode helpers for block layout XDR.

## Important APIs/data structures
- `PNFS_BLOCK_LAYOUT4_SIZE` defines the zero-extent on-wire layout size.
- `struct pnfs_block_extent` describes a file/storage extent and state.
- `struct pnfs_block_range` describes SCSI layout commit ranges.
- `struct pnfs_block_layout` holds a counted flexible array of extents.
- `struct pnfs_block_volume` represents simple block or SCSI device volume info.
- `struct pnfs_block_deviceaddr` holds counted device volumes.
- Encode/decode prototypes connect layout ops to XDR helpers.

## Control flow
The header has no runtime flow. It defines the data contract between `blocklayout.c`, `blocklayoutxdr.c`, and NFSD layout dispatch.

## Dependencies
It depends on block device definitions, NFSD NFSv4 XDR types, SCSI designator constants, and iomap/xdr stream forward declarations.

## Integration points
`blocklayout.c` fills these structures and passes them to XDR encoders. `blocklayoutxdr.c` consumes and produces them. NFSD pNFS operations expose the resulting opaque bodies to NFSv4.1 clients.

## Risks
Flexible-array sizing and counted fields must match allocations. `PNFS_BLOCK_UUID_LEN` bounds UUID allocation despite protocol flexibility. Wire-size constants must remain synchronized with encoding code.

## Test/build signals
Build signal is successful pNFS block/SCSI layout compilation. Runtime coverage comes from block/SCSI layoutget, getdeviceinfo, and layoutcommit interoperability tests.
