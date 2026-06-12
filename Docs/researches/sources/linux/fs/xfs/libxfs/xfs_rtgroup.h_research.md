# Research: sources/linux/fs/xfs/libxfs/xfs_rtgroup.h

## Purpose
This header defines the public incore realtime group interface: RTG metadata inode slots, the `struct xfs_rtgroup` layout, typed wrappers around generic group references, realtime block/group conversion helpers, RTG locking flags, RTG inode helpers, and feature-gated declarations for realtime support.

## Important APIs/Data Structures
- `enum xfs_rtg_inodes` identifies bitmap, summary, rmap, and refcount metadata inodes.
- `struct xfs_rtgroup` embeds `struct xfs_group`, stores per-RTG inode pointers, cached extent count, realtime summary/open-zone state, and zoned GC count.
- `to_rtg`, `rtg_group`, `rtg_mount`, `rtg_rgno`, `rtg_blocks`, `rtg_bitmap`, `rtg_summary`, `rtg_rmap`, and `rtg_refcount` provide typed accessors.
- `xfs_rtgroup_get/hold/put/grab/rele/next_range/next` wrap passive and active generic group references.
- `xfs_rgbno_to_rtb`, `xfs_rtb_to_rgno`, `xfs_rtb_to_rgbno`, `xfs_rtb_to_daddr`, and `xfs_daddr_to_rtb` translate between RTG-relative, realtime block, and disk-address spaces.

## Control Flow
Most code is inline accessor/conversion logic. Feature declarations are split by `CONFIG_XFS_RT`: full prototypes are available when realtime support is built, while no-op or failure macros are supplied otherwise. Address conversion uses generic group geometry; for RTG filesystems without disk-address gaps it compacts group-relative block numbers onto device-address order.

## Dependencies
The header depends on `xfs_group.h` and forward declarations for mount, transaction, inode, and buffer objects. Inline conversions depend on fields in `xfs_mount::m_groups[XG_TYPE_RTG]`, superblock realtime geometry, `xfs_has_rtgroups`, and block-size conversion macros.

## Integration Points
This is the main include for code that needs typed RTG access. `xfs_rtgroup.c` implements the non-inline declarations. Realtime rmap/refcount btree code receives `struct xfs_rtgroup` pointers from these APIs. Superblock and type verifiers use the conversion helpers to validate realtime addresses.

## Risks
The conversions encode assumptions about group block logs, masks, disk-address gaps, and `sb_rtstart`. Any mismatch between superblock geometry and cached group geometry can produce silent wrong-address calculations. Callers must respect the distinction between passive and active references and must not use `xfs_verify_rgbno/rgbext` outside RTG-enabled filesystems.

## Test/Build Signals
Compile-time signals include `CONFIG_XFS_RT` and the `MAX_LOCKDEP_SUBCLASSES` assertion. Runtime test signals come from mount/growfs realtime geometry, zoned RT address conversion, and callers that iterate RTGs or validate realtime extents.
