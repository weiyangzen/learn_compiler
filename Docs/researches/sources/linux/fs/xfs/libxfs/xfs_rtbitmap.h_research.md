# Research: sources/linux/fs/xfs/libxfs/xfs_rtbitmap.h

## Purpose
`xfs_rtbitmap.h` declares realtime bitmap and summary helper APIs and provides inline conversion functions between realtime blocks, realtime extents, realtime-group block numbers, bitmap file offsets, bitmap words, and summary offsets.

## Important APIs and Data Structures
- `struct xfs_rtalloc_args` carries realtime group, mount, transaction, cached bitmap/summary buffers, and their file offsets.
- Unit conversion helpers include `xfs_rtx_to_rtb`, `xfs_rgbno_to_rtx`, `xfs_rtbxlen_to_blen`, `xfs_rtxlen_to_extlen`, `xfs_extlen_to_rtxmod`, `xfs_extlen_to_rtxlen`, `xfs_blen_to_rtbxlen`, `xfs_blen_to_rtxoff`, `xfs_blen_roundup_rtx`, `xfs_rtb_to_rtx`, `xfs_rgbno_to_rtxoff`, `xfs_rtb_to_rtxoff`, and file-offset round up/down helpers.
- Bitmap addressing helpers include `xfs_rtx_to_rbmblock`, `xfs_rtx_to_rbmword`, `xfs_rbmblock_to_rtx`, `xfs_rbmblock_wordptr`, `xfs_rtbitmap_getword`, and `xfs_rtbitmap_setword`.
- Summary addressing helpers include `xfs_rtsumoffs`, `xfs_rtsumoffs_to_block`, `xfs_rtsumoffs_to_infoword`, `xfs_rsumblock_infoptr`, `xfs_suminfo_get`, and `xfs_suminfo_add`.
- `struct xfs_rtalloc_rec` describes a free realtime extent returned by query callbacks.

## Control Flow
Callers use inline conversion helpers to translate filesystem block units to realtime extent units before calling bitmap operations. Bitmap and summary word accessors hide the format difference between realtime-group buffers, which have headers and big-endian fields, and legacy buffers, which expose raw words. When `CONFIG_XFS_RT` is enabled, the header declares the full bitmap/free/query/create API; otherwise it provides stubs returning `-ENOSYS` or zero geometry.

## Dependencies
The header depends on realtime group definitions, mount realtime geometry fields such as `m_rtxblklog`, `m_rtxblkmask`, `m_rtx_per_rbmblock`, block word sizes, and realtime bitmap/summary buffer ops. It relies on XFS bit/word sizing constants and on the presence or absence of realtime groups to choose layout rules.

## Integration Points
The implementation in `xfs_rtbitmap.c` uses these helpers for all bitmap and summary addressing. Allocation, free, growfs, and query paths depend on the declared APIs. `xfs_rtblock_ops` selects the appropriate verifier for bitmap or summary buffers based on realtime-group support and inode type.

## Risks
The conversion helpers use fast shifts when realtime extent size is a power of two and divisions otherwise; callers must supply values aligned to realtime extents where required. Legacy and rtgroup layouts have different header and endian handling, so direct buffer access must go through the provided helpers. The non-RT stubs make it possible to build without realtime support, but callers must handle `-ENOSYS`.

## Test and Build Signals
Compile-time signals include both `CONFIG_XFS_RT` and non-RT configurations. Runtime tests should cover power-of-two and non-power-of-two realtime extent sizes, rtgroup and legacy buffer layouts, bitmap block/word conversions at boundaries, summary offset conversions, free/query APIs, and non-RT stub behavior.
