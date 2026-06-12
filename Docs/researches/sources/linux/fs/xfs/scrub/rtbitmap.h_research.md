# Research: sources/linux/fs/xfs/scrub/rtbitmap.h

## Purpose
This header defines shared state for realtime bitmap scrub and repair. It also declares the repair setup helper and computes the amount of scratch word storage needed in `struct xchk_rtbitmap`.

## Important APIs/Data Structures
`struct xchk_rtbitmap` stores scrub context, computed geometry (`rextents`, `rbmblocks`, `rextslog`), block reservation, progress fields for free/used scans, repair exchange state, rtgroup lock flags, xfile write position, and flexible `words[]` scratch storage. The header defines `xrep_wordoff_t`, `xrep_wordcnt_t`, and `XREP_RTBMP_WORDMASK`.

## Control Flow
The header itself has minimal control flow. `xchk_rtbitmap_wordcnt` returns one filesystem block of rtword scratch space when repair might run, and zero for scrub-only operation. `xrep_setup_rtbitmap` is a real declaration with online repair or a zero-return stub without it.

## Dependencies
It depends on XFS realtime word formats, repair exchange structures, realtime allocation arguments, and scrub context declarations.

## Integration Points
`rtbitmap.c` allocates this structure during setup. `rtbitmap_repair.c` uses the repair fields, scratch words, xfile offsets, and temp-exchange state to build and swap replacement bitmap contents.

## Risks
The flexible-array allocation must match the repair path's expectation of a full filesystem block of words. Incorrect reservation or scratch sizing can break bulk bitmap writes.

## Test/Build Signals
Compile coverage should include online repair enabled and disabled. Runtime sizing can be checked by repair paths that bulk-copy `mp->m_sb.sb_blocksize >> XFS_WORDLOG` words.
