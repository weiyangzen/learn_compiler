# Research: sources/linux/fs/xfs/scrub/iscan.c

## Purpose
`iscan.c` implements live inode scans for scrub and repair. It walks allocated inodes while coordinating with live update hooks so callers can build or verify metadata indexes on an active filesystem.

## Important APIs/Data Structures
The implementation operates on `struct xchk_iscan`. Public functions are `xchk_iscan_start`, `xchk_iscan_finish_early`, `xchk_iscan_iter`, `xchk_iscan_iter_finish`, `xchk_iscan_teardown`, `xchk_iscan_mark_visited`, and `xchk_iscan_want_live_update`.

## Control Flow
Start picks a rotor-based AG/inode starting point and initializes cursors. Iteration advances through inobt records under AGI protection, masks skipped target inodes, batches up to one inode chunk of allocated inodes, igets them with no-retry/dontcache flags, and hands references to callers. Callers mark each locked inode visited. Live update predicates compare requested inode numbers against visited ranges, wraparound state, skipped batch bits, and aborted state.

## Dependencies
This file depends on inobt lookup, AGI locking, inode cache iget, inodegc push/flush, scrub termination checks, mutexes, and tracepoints.

## Integration Points
Find-parent repair, dinode mode recovery, and other live rebuilders use iscan to scan all inodes while their hooks capture post-visit mutations. The trylock-AGI mode supports callers already holding locks that could deadlock with blocking AGI acquisition.

## Risks
Cursor correctness is central: sparse inumber gaps must advance visited state, skipped newly allocated inodes must force live updates, and iget retry loops must avoid deadlock with inodegc or AGI locks. Aborted scans must suppress further live-update requests.

## Test/Build Signals
Tests should exercise full wraparound scans, sparse AGs, skipped inodes, inode allocation/free races, inodegc busy retries, trylock AGI behavior, early finish, abort state, and live-update range predicates.
