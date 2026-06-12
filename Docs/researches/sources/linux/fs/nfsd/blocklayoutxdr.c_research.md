# Research: sources/linux/fs/nfsd/blocklayoutxdr.c

## Purpose
This file encodes and decodes opaque pNFS block/SCSI layout bodies for NFSD. It serializes `LAYOUTGET` extents and `GETDEVICEINFO` device addresses, and decodes `LAYOUTCOMMIT` layoutupdate extents into iomaps.

## Important APIs/data structures
- `nfsd4_block_encode_layoutget` encodes block/SCSI extent arrays.
- `nfsd4_block_encode_getdeviceinfo` encodes a block device address with one or more volumes.
- `nfsd4_block_decode_layoutupdate` decodes block layout commit extents.
- `nfsd4_scsi_decode_layoutupdate` decodes SCSI layout commit ranges.
- Helpers use `struct pnfs_block_layout`, `pnfs_block_extent`, `pnfs_block_deviceaddr`, `pnfs_block_volume`, and `struct iomap`.

## Control flow
Layoutget reserves XDR space for a length, extent count, and each extent's device ID, file offset, length, storage offset, and state. Deviceinfo handles the zero-maxcount special case by encoding length zero, otherwise reserves a header and encodes each simple or SCSI volume, then backfills total length and volume count. Layoutupdate decoders validate the declared count against remaining bytes, allocate an iomap array, decode each extent/range, enforce block-size alignment, validate allowed extent state for block layout, and return the decoded array.

## Dependencies
The file depends on SunRPC XDR stream helpers, NFSD XDR helpers, pNFS block/SCSI constants, iomap, exportfs types, and `nfserrno` translation.

## Integration points
`blocklayout.c` calls these functions from layout ops. `blocklayoutxdr.h` declares the shared structures and prototypes. NFSD NFSv4 XDR code treats the results as opaque layout bodies.

## Risks
Length calculations must match the protocol exactly or clients will reject layout bodies. Decoders must free allocated iomaps on any validation failure. Alignment checks protect filesystem block operations. `GETDEVICEINFO` maxcount zero behavior follows RFC guidance and must remain compatible.

## Test/build signals
Build signal is pNFS block/SCSI layout support. Runtime validation should encode/decode known block layouts, reject malformed lengths, reject unaligned offsets/lengths, reject non-readwrite block commit extents, handle maxcount zero, and interoperate with pNFS clients for `LAYOUTGET`, `GETDEVICEINFO`, and `LAYOUTCOMMIT`.
