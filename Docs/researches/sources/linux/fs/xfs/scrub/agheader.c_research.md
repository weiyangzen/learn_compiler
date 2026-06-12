# Research: sources/linux/fs/xfs/scrub/agheader.c

## Purpose
This file implements online scrub checks for XFS allocation group headers: secondary superblocks, AGF, AGFL, and AGI. It validates on-disk header fields against mounted filesystem geometry, in-core per-AG state, and cross-reference btrees.

## Important APIs and Data Structures
- `xchk_setup_agheader` prepares filesystem-level scrub and enables intent draining if needed.
- `xchk_superblock`, `xchk_agf`, `xchk_agfl`, and `xchk_agi` are the main scrub entry points.
- `struct xchk_agfl_info` tracks AGFL claimed count, observed entries, and temporary uniqueness storage.
- XFS header structures used directly include `struct xfs_dsb`, `struct xfs_agf`, and `struct xfs_agi`.
- Cross-reference helpers include `xchk_xref_is_used_space`, `xchk_xref_is_only_owned_by`, `xchk_xref_is_not_shared`, and `xchk_xref_is_not_cow_staging`.

## Control Flow
Secondary superblock scrub skips AG 0, reads the requested secondary superblock, normalizes verifier failures into corruption, compares geometry and feature fields against the primary superblock, checks unused tail bytes, and cross-references block ownership. AGF scrub reads AG headers, checks AG length, btree roots and levels, AGFL counters, and in-core free-space counters before walking allocation, rmap, and refcount btrees for derived counter validation. AGFL scrub reads AGF and AGFL, validates the AGFL block itself, walks claimed AGFL entries, records them in memory, and sorts them to catch duplicates. AGI scrub validates inode btree roots, inode counters, `newino`, `dirino`, unlinked buckets, padding, in-core counters, and the in-memory unlinked inode chain.

## Dependencies
The file depends on core XFS geometry, buffer, btree, allocation, inode allocation, rmap, refcount, inode, and per-AG APIs. It includes scrub common helpers for setup, error processing, corruption/preen marking, and AG cursor lifecycle.

## Integration Points
These functions are called by the scrub dispatch path for AG header scrub types. They share `sc->sa` AG state and leave teardown to common scrub cleanup. Repair code in `agheader_repair.c` is expected to use the corruption/preen signals emitted here.

## Risks
The checks assume AG 0 was validated at mount, so primary superblock corruption is outside this file's scope. Cross-reference checks are conditional on cursor availability and can be skipped after primary corruption is detected. AGFL repair/scrub depends on AGF counters, so a badly corrupt AGF can make AGFL validation less informative.

## Test and Build Signals
Build coverage requires XFS scrub sources to compile with allocation, rmap, reflink, metadir, zoned, and inobt-count feature conditionals. Runtime signals are scrub flags such as `XFS_SCRUB_OFLAG_CORRUPT` and preen bits for secondary superblock fields that can legitimately drift.
