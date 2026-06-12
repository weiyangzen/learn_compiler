# Research: sources/linux/fs/xfs/xfs_exchmaps_item.h

## Purpose
Defines the in-core log item structures and public queueing API for XFS file mapping exchange intents.

## Important APIs/Data Structures
`struct xfs_xmi_log_item` embeds a generic log item, refcount, and `xfs_xmi_log_format`. `struct xfs_xmd_log_item` embeds a generic done item, points to the related XMI, and stores `xfs_xmd_log_format`. The header declares slab caches `xfs_xmi_cache` and `xfs_xmd_cache`, forward-declares `struct xfs_exchmaps_intent`, and exposes `xfs_exchmaps_defer_add`.

## Control Flow
The header documents the intent/done sequence: XMI items are logged in the first transaction of a rolled series; XMD items are logged in transactions that complete the associated bmbt updates. If a crash occurs before final completion, recovery replays the remaining exchange work from the XMI.

## Dependencies
Forward-declares mount and kmem cache structures. Consumers require XFS log format, transaction, and exchange intent definitions.

## Integration Points
Included by exchange mapping implementation and log item code. The structures connect exchange-range deferred work to the generic XFS intent-item recovery model.

## Risks
The ondisk/in-core format contract must preserve enough file-handle and range information for recovery. Reference counting must match the implementation's AIL and done-item release rules.

## Test/Build Signals
Build failures catch missing caches or queueing API mismatches. Runtime signals include logged XMI/XMD records, recovery of incomplete exchanges, and no leaked intent items after completion or abort.
