# Research: sources/linux/drivers/md/md.h

## Purpose
This header defines the core in-kernel interfaces and state containers for Linux MD RAID arrays. It is the common contract for MD devices, member devices, personalities, sync/recovery threads, sysfs integration, metadata writes, request handling, and helper predicates.

## Important APIs/data structures
Key structures are `md_rdev` for a component block device, `mddev` for an array, `md_personality` for RAID-level operations, `md_thread` for background work, and `md_io_clone` for cloned bios. Important enums include `sync_action`, `flag_bits`, `mddev_flags`, `mddev_sb_flags`, `recovery_flags`, and `md_ro_state`. Public functions cover array lifecycle (`md_alloc`, `md_run`, `md_stop`), metadata (`md_update_sb`, `md_write_metadata`), IO (`md_handle_request`, `md_flush_request`), recovery (`md_check_recovery`, `md_do_sync`), and rdev lookup.

## Control flow
MD personalities register callbacks through `md_personality`; array IO enters through `md_handle_request` and is delegated to the active personality. Recovery state is tracked with `mddev->recovery`, `sync_action`, and `md_thread` workers. Lock helpers suspend, lock, unlock, and resume arrays around reconfiguration.

## Dependencies
The header depends on block layer, badblocks, kobject/sysfs, lists, mutexes, timers, workqueues, `md_u.h`, and block trace events.

## Integration points
It integrates personalities, bitmaps, clustered MD, DM-backed MD devices, sysfs attributes, block queue limit stacking, and metadata superblock handling.

## Risks
State is highly concurrent: `reconfig_mutex`, `open_mutex`, spinlocks, atomics, percpu refs, RCU, and wait queues must be respected. Flag misuse can corrupt recovery decisions or expose unsafe IO paths. The duplicated `unregister_md_submodule` declaration is harmless but notable.

## Test/build signals
Build coverage comes from MD and RAID personality compilation. Runtime signals include sysfs `sync_action`, `degraded`, metadata events, badblock behavior, recovery progress, and block trace remap output.
