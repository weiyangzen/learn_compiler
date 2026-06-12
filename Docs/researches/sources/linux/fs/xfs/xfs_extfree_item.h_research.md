# Research: sources/linux/fs/xfs/xfs_extfree_item.h

## Purpose
This header defines the in-kernel EFI/EFD log item structures and declares the public helpers for deferred extent-free logging.

## Important APIs and Data Structures
- `XFS_EFI_MAX_FAST_EXTENTS` and `XFS_EFD_MAX_FAST_EXTENTS` define the small-item cache thresholds.
- `struct xfs_efi_log_item` embeds `struct xfs_log_item`, reference count, next-extent counter, and on-disk EFI format.
- `struct xfs_efd_log_item` embeds the done log item, links to the EFI, tracks next completed extent, and embeds the EFD format.
- `xfs_efi_log_item_sizeof` and `xfs_efd_log_item_sizeof` compute variable-size allocations.
- `xfs_extent_free_defer_add`, `xfs_efi_log_space`, and `xfs_efd_log_space` are exported to other XFS internals.

## Control Flow
There is no main executable flow. The inline size helpers compute allocation sizes from the variable-length log format structures. The implementation uses the declarations to create EFI intents, EFD done items, format them into the log, and recover them.

## Dependencies
The header depends on XFS log item and log format definitions being visible before use. It forward-declares `struct xfs_mount`, `struct kmem_cache`, and `struct xfs_extent_free_item`.

## Integration Points
Transaction defer code and extent-free paths include this header to add free-intent work to a transaction. Log space reservation code calls the log-space helpers. Cache setup/teardown code uses the extern `xfs_efi_cache` and `xfs_efd_cache`.

## Risks
The variable-size structure layout must match the log format helpers exactly. The EFI reference-count semantics described in the comments are core to log recovery correctness; callers must hold and release references according to the intent/done lifecycle.

## Test and Build Signals
Build coverage should validate `offsetof`-based size helpers against all supported extent counts. Recovery and transaction tests should exercise both fast-cache and large-allocation paths for EFI/EFD items.
