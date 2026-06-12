# Research: sources/linux/fs/afs/xdr_fs.h

## Purpose
This header defines packed AFS file-server XDR layouts used by AFS directory and file-status decoding code. It also centralizes directory block sizing constants and the standardized directory-entry slot calculation.

## Important APIs/Data Structures
- `struct afs_xdr_AFSFetchStatus` mirrors the AFS fetch-status wire record, including type, link count, size/data-version halves, ownership/access fields, timestamps, lock count, and abort code.
- Directory constants such as `AFS_DIR_HASHTBL_SIZE`, `AFS_DIR_DIRENT_SIZE`, `AFS_DIR_BLOCK_SIZE`, `AFS_DIR_BLOCKS_PER_PAGE`, and maximum block/slot limits describe the AFS on-wire directory format.
- `union afs_xdr_dirent` represents a 32-byte directory slot or extended-name slot.
- `struct afs_xdr_dir_hdr`, `union afs_xdr_dir_block`, and `struct afs_xdr_dir_page` model directory block/page layout.
- `afs_dir_calc_slots(size_t name_len)` computes how many directory slots a name consumes.

## Control Flow
The header has no runtime control flow beyond `afs_dir_calc_slots()`. That inline helper accounts for the NUL terminator and applies the AFS-standard slot calculation based on a 16-byte first-slot name assumption and 32-byte slot size.

## Dependencies
It depends on kernel integer types, `__be32`/`__be16`, `PAGE_SIZE`, and packed-structure semantics. Consumers are responsible for byte-order conversion and validation when interpreting records.

## Integration Points
AFS file-server client code includes this header when decoding status and directory payloads. Directory lookup, readdir, and validation code use the block/slot constants and slot calculator to navigate the on-wire directory format. YFS client code includes this header alongside YFS protocol definitions for shared file-server status concepts.

## Risks
The directory slot calculation intentionally preserves a historical miscalculation; "fixing" it to the apparent 20-byte first-slot capacity would break compatibility. Packed XDR structs must not be accessed as host-endian values without conversion. Constants assume page sizes that are multiples of the AFS directory block size.

## Test/Build Signals
Build failures would surface quickly in AFS directory/status clients if structure names or constants drift. Runtime signals include correct readdir/lookup behavior for short, boundary-length, and extended names, plus accurate status decoding for large file sizes and data versions split into high/low fields.
