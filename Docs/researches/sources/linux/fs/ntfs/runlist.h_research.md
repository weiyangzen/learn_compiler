# Research: sources/linux/fs/ntfs/runlist.h

## Purpose
`runlist.h` defines the public runlist data model and declares helpers for VCN-to-LCN mapping, mapping-pairs conversion, and range editing.

## Important APIs/Data Structures
- `struct runlist_element` stores `vcn`, `lcn`, and `length` in clusters.
- `struct runlist` wraps a runlist pointer with an `rw_semaphore`, element count, and lookup hint.
- `ntfs_init_runlist()` initializes a runlist to empty with a ready lock.
- Negative LCN sentinels define special states: `LCN_DELALLOC`, `LCN_HOLE`, `LCN_RL_NOT_MAPPED`, `LCN_ENOENT`, `LCN_ENOMEM`, `LCN_EIO`, and `LCN_EINVAL`.
- Function declarations cover merge, mapping-pairs decompress/build/size, VCN lookup, truncate, sparse detection, compressed size, insert range, punch hole, collapse range, and reallocation.

## Control Flow
The only inline flow is initialization: clear the runlist pointer, initialize the read/write semaphore, reset count, and set the hint to `-1`. All substantial algorithms are implemented in `runlist.c`.

## Dependencies
The header includes `volume.h` for `struct ntfs_volume` and uses `struct attr_record` from NTFS layout definitions available through normal include chains. Callers are responsible for locking according to each function's contract.

## Integration Points
Non-resident attribute code stores mappings in `struct runlist`. MFT allocation and writeback use runlists to find physical clusters. File-space manipulation code uses punch, insert, collapse, and truncate declarations to update attribute mappings.

## Risks
The sentinel numeric ordering is used by implementation comparisons; changing values can break sparse/not-mapped/error classification. Most functions with `_nolock` or comments requiring caller serialization assume the caller already holds `runlist.lock`. Success paths for some edit APIs transfer ownership by freeing input runlists.

## Test/Build Signals
Build signals are structure layout and prototype agreement across attribute, allocation, and writeback users. Runtime signals include correct VCN-to-LCN translation, safe handling of holes/not-mapped regions, and stable range edits under locked runlist access.
