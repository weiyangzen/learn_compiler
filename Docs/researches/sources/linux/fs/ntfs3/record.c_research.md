# Research: sources/linux/fs/ntfs3/record.c

## Purpose
`record.c` implements low-level MFT-record operations for NTFS3. It allocates, reads, writes, formats, enumerates, searches, inserts, removes, resizes, and repacks attributes inside one MFT record.

## Important APIs/Data Structures
- `mi_get()`, `mi_put()`, and `mi_init()` allocate and initialize `struct mft_inode`.
- `mi_read()` reads an MFT record through NTFS block/run helpers and validates the record size.
- `mi_enum_attr()` iterates attributes while checking ordering, alignment, bounds, resident/nonresident invariants, VCN ranges, allocation sizes, compression/sparse metadata, and volume bounds.
- `mi_find_attr()` searches by type, name, and optional id.
- `mi_write()` writes dirty MFT records and flags MFT mirror updates.
- `mi_format_new()` creates a new in-memory record from the superblock template and handles reused sequence numbers.
- `mi_insert_attr()`, `mi_remove_attr()`, `mi_resize_attr()`, and `mi_pack_runs()` mutate attribute layout inside the record.

## Control Flow
The main read path initializes a `mft_inode`, reads the record through `$MFT` runs, attempts to load missing runs after `-ENOENT`, tolerates fixup repair by marking the record dirty, and rejects records whose `total` does not match the superblock record size. Attribute enumeration starts at `rec->attr_off`, validates each attribute before returning it, and marks the inode bad on structural corruption. Insert and remove paths maintain attribute order, hard-link counts for indexed filename attributes, record `used` size, and dirty flags.

## Dependencies
This file depends on kernel filesystem helpers and local `debug.h`, `ntfs.h`, and `ntfs_fs.h`. It calls `ntfs_read_bh()`, `ntfs_write_bh()`, `ntfs_get_bh()`, `attr_load_runs_vcn()`, `run_pack()`, `ntfs_cmp_names()`, `ntfs_set_state()`, and inode-dirty helpers defined elsewhere in NTFS3.

## Integration Points
- Used by higher-level inode and attribute-list code to access base and extent MFT records.
- Uses `runs_tree` state from `$MFT` to locate records on disk.
- Works with `ntfs_sb_info::new_rec` created during mount.
- Notifies mount/sync paths about MFT mirror updates through `NTFS_FLAGS_MFTMIRR`.

## Risks
- `mi_enum_attr()` is a critical parser for untrusted MFT bytes; missing any bound or overflow check would affect all metadata access.
- Mutating records with `memmove()` requires precise `used`, `size`, and tail calculations.
- `mi_new_attt_id()` must avoid attribute-id reuse conflicts when `next_attr_id` wraps.
- `mi_pack_runs()` temporarily creates a gap in the record and must restore the tail correctly on packing failure.
- Fixup failures are treated as dirty records in some cases, so recovery behavior needs careful validation.

## Test/Build Signals
- Build coverage should include 32-bit and 64-bit cluster configurations.
- xfstests that create fragmented files, hard links, many attributes, and attribute lists are relevant.
- Fuzzed MFT records should be rejected without out-of-bounds access.
- Tests should verify MFT mirror updates after writes to mirrored records.
