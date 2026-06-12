# Research: sources/linux/fs/xfs/libxfs/xfs_types.h

## Purpose
This header defines core XFS scalar types, null sentinels, filesystem size limits, inode fork IDs, name and extent records, refcount/rmap records, reservation enums, group/free-counter enums, and verifier prototypes. It is a foundational type contract for libxfs.

## Important APIs/Data Structures
- Typed aliases cover AG blocks, RTG blocks, AG/RTG numbers, filesystem blocks, realtime blocks, file offsets, extent lengths, and log sequence numbers.
- Null sentinels include `NULLFSBLOCK`, `NULLRTBLOCK`, `NULLAGBLOCK`, `NULLRGBLOCK`, `NULLAGNUMBER`, `NULLRGNUMBER`, `NULLFSINO`, and others.
- Size constants define block, sector, CRC block, name length, and realtime bitmap word geometry.
- `struct xfs_bmbt_irec`, `struct xfs_refcount_irec`, and `struct xfs_rmap_irec` are central in-memory extent/refcount/rmap records.
- Enums define refcount domains, AG reservation types, btree record-packing results, group types, and free-counter classes.
- Verifier prototypes are implemented in `xfs_types.c`.

## Control Flow
The header contains no executable control flow except macro constants. It establishes type distinctions and symbolic values that guide control flow in implementation files.

## Dependencies
The header assumes standard integer types and XFS inode number/link count definitions are available from surrounding includes. Verifier prototypes depend on `struct xfs_mount`.

## Integration Points
Nearly every file in this subset uses these types directly or indirectly. RTG work depends on `xfs_rgblock_t`, `xfs_rgnumber_t`, `XG_TYPE_RTG`, and `XC_FREE_RTEXTENTS/RTAVAILABLE`; btree files depend on rmap/refcount records; transaction and scrub code use block and extent types.

## Risks
Type width or sentinel changes are ondisk- and ABI-sensitive. Some comments document behavioral expectations, such as `XFS_AG_RESV_IGNORE` being only for specific repair flows. Group and free-counter enums must stay aligned with tracing/string tables and mount arrays.

## Test/Build Signals
Compile coverage across libxfs is the primary signal for type changes. Runtime signals include verifier behavior, tracing/string mapping correctness, and feature-specific tests for RTG and zoned free counters.
