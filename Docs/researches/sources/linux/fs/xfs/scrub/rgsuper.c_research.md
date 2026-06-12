# Research: sources/linux/fs/xfs/scrub/rgsuper.c

## Purpose
This file scrubs and repairs the realtime group superblock metadata. Current logic only supports rtgroup zero, treating the mounted and already-validated realtime superblock as structurally trusted and focusing on cross-reference checks.

## Important APIs/Data Structures
Entry points are `xchk_setup_rgsuperblock`, `xchk_rgsuperblock`, and, with online repair, `xrep_rgsuperblock`. The file uses `sc->sr.rtg`, rtgroup locks, and realtime rmap owner information such as `XFS_RMAP_OINFO_FS`.

## Control Flow
Setup allocates a transaction with no block reservation. Scrub rejects nonzero realtime groups with `-ENOENT`, obtains an existing rtgroup reference, locks the bitmap in shared mode, and calls `xchk_rgsuperblock_xref`. The xref checks that rtgroup block zero is used realtime space and is owned only by filesystem metadata. Repair logs the superblock with `xfs_log_sb`.

## Dependencies
The file depends on realtime group initialization and locking helpers, realtime bitmap xref helpers, realtime rmap xref helpers, transactions, and common repair declarations.

## Integration Points
The scrubber integrates with the realtime metadata scrub operation for group superblocks. Its xrefs depend on functions implemented in the rtbitmap and rtrmap scrub files in this subset.

## Risks
Only rtgroup zero is accepted, so future use of higher group superblocks would need explicit extension. Since structural validation is delegated to mount-time checks, this scrubber is only as strong as cross-reference availability.

## Test/Build Signals
Expected nonzero rtgroup input returns `-ENOENT`. Corruption signals come from xref helpers marking realtime bitmap or rmap inconsistencies. Repair success is a logged superblock transaction.
