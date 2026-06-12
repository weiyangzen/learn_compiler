# Research: sources/linux/drivers/md/md.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5e98b620658f_0001: lines 1-10021
- chunk_9e74ad5131b9_0002: lines 10022-11011

## Synthesized Findings

### chunk_5e98b620658f_0001 lines 1-10021

# Chunk Research: chunk_5e98b620658f_0001

Source path: `sources/linux/drivers/md/md.c`
Line range: 1-10021

## Scope

This chunk covers the first 10021 lines of the Linux MD core driver implementation. It includes the module includes and global state, MD array and member-device lifetime management, metadata/superblock handling for native 0.90 and 1.x formats, sysfs and ioctl control surfaces, array run/stop/read-only transitions, block-device operations, MD worker threads, `/proc/mdstat`, submodule registration, clustered/bitmap integration points, write accounting, bio cloning/accounting helpers, and the main sync/recovery loop through `md_do_sync()`.

The chunk ends inside `rdev_addable()`, just after its early checks. The later spare/recovery scheduler helpers and module init/exit code are outside this chunk.

## APIs and Externally Visible Entry Points

- Event, request, and I/O helpers:
  - `md_new_event()` increments the global MD event counter and wakes `/proc/mdstat` poll waiters.
  - `md_handle_request()` gates bios through array suspension and the active-I/O percpu ref before calling the personality `make_request()` method.
  - `md_flush_request()` fans a flush bio out to all non-faulty active component devices, using `md_end_flush()` to complete the parent bio.
  - `sync_page_io()` performs synchronous single-page metadata/data I/O to an rdev, respecting `meta_bdev`, `sb_start`, reshape data offsets, and normal data offsets.
  - `md_submit_discard_bio()`, `md_account_bio()`, `md_write_start()`, `md_write_inc()`, `md_write_end()`, and `md_allow_write()` are exported helpers used by RAID personalities for write lifecycle, bitmap accounting, discard submission, and clean-to-dirty transitions.

- Array and rdev lifetime:
  - `mddev_init()`/`mddev_destroy()` initialize and release per-array refs, biosets, locks, wait queues, timers, and work items.
  - `mddev_suspend()`/`mddev_resume()` quiesce and re-enable normal I/O using `active_io`, `suspend_mutex`, `sb_wait`, and memalloc-noio scope.
  - `mddev_unlock()` is the central unlock path for `reconfig_mutex`; it also performs deferred sysfs/rdev deletion and wakes management threads.
  - `md_rdev_init()`/`md_rdev_clear()` initialize and clear component-device state, bad-block state, and metadata pages.
  - `md_find_rdev_nr_rcu()` and `md_find_rdev_rcu()` are RCU lookup helpers by descriptor number or dev_t.
  - `md_alloc()` creates an MD block device, gendisk, kobject, and sysfs tree; `mddev_delayed_delete()` later handles deferred gendisk deletion/freeing.

- Metadata and superblocks:
  - `md_write_metadata()` writes superblock, bad-block, bitmap, and related metadata pages to component devices and tracks pending writes.
  - `md_super_wait()` waits for all queued metadata writes and requests a rewrite when failfast metadata I/O indicates one is needed.
  - `md_update_sb()` is the central metadata update engine. It updates in-memory superblocks, writes them, handles clustered metadata locks, acknowledges bad blocks, clears blocked flags, updates recovery checkpoints, and repeats if clean/device state changed while writing.
  - `md_check_no_bitmap()` is exported for personalities that do not support bitmaps.
  - `md_set_array_sectors()` sets exported array capacity unless userspace has pinned `external_size`.

- Array control:
  - `md_run()` validates devices, loads personalities, checks metadata/data overlap, creates bitmaps, starts consistency policies, links sysfs rdevs, sets recovery-needed state, and publishes events.
  - `do_md_run()` wraps `md_run()`, loads bitmap state, starts personality startup hooks, updates capacity, clears `MD_NOT_READY`, and emits uevents.
  - `md_start()` calls the personality `start()` hook under `MD_RECOVERY_WAIT`.
  - `md_stop_writes()` freezes recovery, stops the sync thread, flushes/quiesces writes, marks clean metadata, and tears down write-behind serialization.
  - `md_stop()` is the dm-raid-facing stop helper.
  - `md_idle_sync_thread()`, `md_frozen_sync_thread()`, and `md_unfrozen_sync_thread()` control sync-thread frozen/idle state.
  - `md_do_sync()` is the exported main resync/recovery/check/repair/reshape worker loop.

- Thread and error hooks:
  - `md_register_thread()`, `md_unregister_thread()`, and `__md_wakeup_thread()` manage MD kthreads and their wakeup protocol.
  - `md_error()` delegates failure handling to the active personality and then schedules recovery, sysfs notifications, event work, and mdstat events.

- Submodule, cluster, and stacking:
  - `register_md_submodule()` and `unregister_md_submodule()` register MD personalities, bitmap backends, cluster ops, and related submodules in the `md_submodule` xarray.
  - `md_setup_cluster()`/`md_cluster_stop()` attach/detach clustered MD operations.
  - `mddev_stack_rdev_limits()`, `mddev_stack_new_rdev()`, `mddev_update_io_opt()`, and `md_init_stacking_limits()` maintain block queue limits for the MD gendisk from component devices and personality geometry.

- User-visible control surfaces:
  - `md_fops` exposes `.submit_bio`, `.open`, `.release`, `.ioctl`, optional `.compat_ioctl`, `.getgeo`, `.check_events`, `.set_read_only`, and `.free_disk`.
  - `md_ioctl()` implements legacy ioctl control paths: version/info queries, disk add/remove/fault operations, bitmap file setting, run/stop/read-only transitions, restart-rw, clustered disk nack, and array-info updates.
  - Sysfs rdev attributes include `state`, `errors`, `slot`, `offset`, `new_offset`, `size`, `recovery_start`, `bad_blocks`, `unacknowledged_bad_blocks`, `ppl_sector`, and `ppl_size`.
  - Sysfs md attributes include array state/configuration, level/takeover, layout, chunk size, raid disk count, metadata version, bitmap type/bits, component and array size, recovery/sync controls, suspend range, reshape controls, consistency policy, fail-last-dev, serialization policy, and logical block size.
  - `/proc/mdstat` is implemented with seq_file operations and `mdstat_poll()`.

## Metadata and Superblock Model

- `struct super_type` abstracts superblock formats with `load_super`, `validate_super`, `sync_super`, `rdev_size_change`, and `allow_new_offset`.
- Format 0.90 support:
  - `super_90_load()` reads the end-of-device superblock, validates magic/version/checksum/UUID/common fields, identifies spare vs active disks, sets rdev offsets, size, descriptor number, and old 4-TB metadata limits.
  - `super_90_validate()` initializes mddev state from the first valid disk, checks event counters for later disks, handles bitmap-assisted old devices, and maps disk state bits to rdev flags.
  - `super_90_sync()` regenerates a 0.90 superblock from mddev/rdev state, including disk role tables, clean/recovery checkpoint state, reshape 0.91 fields, bitmap presence, flags such as write-mostly/failfast, and checksum.
  - 0.90 resize/new-offset helpers reject offset changes and enforce metadata/bitmap placement limitations.
- Format 1.x support:
  - `super_1_load()` computes superblock placement for minor versions 0, 1, and 2; validates magic, version, feature map, checksum, padding, data size, metadata/data overlap, bad-block log, PPL/journal feature fields, and per-device role.
  - `super_1_validate()` initializes mddev from the first valid disk, including reshape fields, bitmap offset, logical block size, journal/PPL flags, recovery offsets, replacement state, and event-counter handling against a freshest device.
  - `super_1_sync()` writes mddev/rdev state back to 1.x metadata, including feature_map bits for bitmap, recovery offset, reshape, new data offset, clustered mode, bad blocks, journal, PPL, replacement role, and dev role table.
  - 1.x resize/new-offset helpers calculate bitmap/badblock/PPL-safe metadata space.
- `sync_super()` dispatches to an mddev override or the `super_types[]` table.
- `analyze_sbs()` chooses the freshest rdev, validates all other devices against it, kicks incompatible devices, and normalizes out-of-range raid roles.

## Control Flow

- Normal bio submission:
  - `md_submit_bio()` rejects missing personalities, broken writes, and writes to read-only arrays, splits to queue limits, clears `REQ_NOMERGE`, then calls `md_handle_request()`.
  - `md_handle_request()` waits while the array or the bio sector range is suspended, honors `REQ_NOWAIT`, takes a live `active_io` ref, calls the personality, and retries when dm-raid prepare-suspend semantics require it.

- Suspend/resume:
  - `mddev_suspend()` must not be called with `reconfig_mutex` held. It kills `active_io`, wakes reshape waiters if needed, waits for active I/O to drain, increments nested suspension count, and enters noio reclaim scope.
  - `__mddev_resume()` decrements the nested suspension count, restores noio scope, resurrects `active_io`, wakes `sb_wait`, optionally marks recovery needed, and wakes management/sync threads.

- Running an array:
  - `md_run()` requires bound devices and no active personality. It may first call `analyze_sbs()`, requests the matching personality module, invalidates component buffers, checks read-only component state, validates metadata/data layout, and calls `pers->run()`.
  - On success it creates/loading bitmaps as needed, sets serialization support for write-mostly write-behind, creates redundancy sysfs attributes for sync-capable personalities, initializes safemode/in-sync state, links raid disks in sysfs, requests recovery, updates metadata if pending, and emits an MD event.
  - `do_md_run()` performs post-run bitmap load, cluster write allowance, personality startup, capacity publish, uevent/sysfs notifications.

- Stopping or switching read/write state:
  - `restart_array()` transitions a read-only or read-auto array back to writable after checking for journal availability and read-only components.
  - `md_set_readonly()` freezes recovery, stops sync, waits for metadata writes, flushes/quiesces writes, then marks the gendisk read-only.
  - `do_md_stop()` freezes and stops sync, optionally stops but keeps devices (`inactive`) or fully disassembles (`clear`), removes sysfs links, clears capacity, exports rdevs, calls `md_clean()`, and marks deleted for non-legacy deletion mode.
  - `__md_stop_writes()` is reused by stop/read-only/dm paths to flush bitmaps, update clean metadata, and destroy write-behind serialization state.

- Sysfs/ioctl mutation:
  - Rdev sysfs stores route through `rdev_attr_store()`, require `CAP_SYS_ADMIN`, take either `mddev_suspend_and_lock()` or `mddev_lock()`, and break sysfs active protection for self-removal.
  - Md sysfs stores route through `md_attr_store()`, require admin permissions for writers, usually take `mddev_lock()` or suspend-and-lock in individual handlers, and invoke md_update_sb/recovery wakeups as needed.
  - `md_ioctl()` first validates command/capability, handles read-only queries without taking `reconfig_mutex`, selectively sets `MD_CLOSING` for stops, chooses suspend-and-lock for operations that mutate device membership or array geometry, upgrades read-auto arrays to writable for metadata-changing commands, and dispatches to the corresponding helper.

- Sync/recovery:
  - `md_sync_action()` derives a current or requested sync action from recovery bits, array writability, active recovery state, reshape position, and rdev recovery needs. Frozen has highest priority.
  - `action_store()` maps sysfs strings to recovery bits and starts/stops/freezes recovery state, rejecting incompatible requests while another sync action runs.
  - `md_do_sync()` validates that recovery can run, obtains clustered resync locks, delays itself when another MD array shares component physical disks unless parallel resync is forced, chooses max sector and starting position, emits mdstat/sysfs events, then loops over sectors calling `bitmap_ops->skip_sync_blocks()` and the personality `sync_request()`.
  - The sync loop updates progress checkpoints, honors user `sync_max`, throttles by speed min/max and idle detection, tracks in-flight recovery I/O via `recovery_active`, and on completion/interruption calls `md_finish_sync()`, sets metadata-change bits, marks `MD_RECOVERY_DONE`, wakes waiters, and returns to the MD management thread.

## State and Data Model

- Global state:
  - `md_submodule` xarray stores personalities, bitmap backends, cluster ops, and other MD submodules.
  - `all_mddevs` plus `all_mddevs_lock` tracks all allocated arrays.
  - `pending_raid_disks` tracks autodetected, not-yet-bound v0.90 member devices for non-module autorun.
  - `md_event_count`/`md_event_waiters` drive `/proc/mdstat` poll notifications.
  - `resync_wait` coordinates sync-thread stop and shared-device resync arbitration.
  - `md_misc_wq` runs sync registration, delayed deletion, and dm-raid event work.
  - Sysctl defaults `sysctl_speed_limit_min`, `sysctl_speed_limit_max`, and `sysctl_sync_io_depth` provide global recovery throttling defaults overridden by per-mddev fields.

- `struct mddev` state manipulated here:
  - Identity and block-device ownership: `unit`, `md_minor`, `gendisk`, kobject/sysfs node refs, openers, hold-active policy, deletion flags.
  - Configuration: `level`, `clevel`, `layout`, `chunk_sectors`, `raid_disks`, `dev_sectors`, `array_sectors`, `external_size`, metadata version/type, UUID, logical block size, max disks.
  - Personality/submodule hooks: `pers`, `private`, `bitmap_ops`, `bitmap_id`, `cluster_ops`, cluster info.
  - Recovery/sync: `recovery` bitmask, `resync_offset`, `resync_min`, `resync_max`, `resync_max_sectors`, `curr_resync`, `curr_resync_completed`, `curr_mark_cnt`, `resync_mark`, `resync_mark_cnt`, mismatch counter, sync action history, sync thread/work.
  - Reshape: `reshape_position`, `reshape_backwards`, `delta_disks`, `new_level`, `new_layout`, `new_chunk_sectors`.
  - Metadata/write state: `sb_flags`, `events`, `can_decrease_events`, `pending_writes`, `writes_pending`, `in_sync`, safemode timer/delay/state.
  - Suspension and locks: `reconfig_mutex`, `open_mutex`, `suspend_mutex`, `active_io`, `suspended`, `suspend_lo`, `suspend_hi`, `sb_wait`, `recovery_wait`.
  - Bitmap/consistency/write-behind: `bitmap_info`, `serial_info_pool`, `MD_HAS_JOURNAL`, `MD_HAS_PPL`, `MD_SERIALIZE_POLICY`, and related flags.

- `struct md_rdev` state manipulated here:
  - Binding: `mddev`, `same_set`, `kobj`, `bdev_file`, `bdev`, optional `meta_bdev`, sysfs dirent refs, disk-holder link.
  - Metadata: `sb_page`, `bb_page`, `sb_loaded`, `sb_start`, `sb_size`, `sb_events`, `desc_nr`, `preferred_minor`.
  - Data mapping: `data_offset`, `new_data_offset`, `sectors`, `raid_disk`, `saved_raid_disk`, `new_raid_disk`, `recovery_offset`.
  - Flags: `Faulty`, `In_sync`, `Journal`, `WriteMostly`, `FailFast`, `Replacement`, `WantReplacement`, `Blocked`, `BlockedBadBlocks`, `Bitmap_sync`, `Candidate`, `CollisionCheck`, and others.
  - Error/accounting: `nr_pending`, `read_errors`, `corrected_errors`, `last_read_error`, `badblocks`, `journal_tail`, PPL fields.
  - Serialization: per-rdev serial bucket arrays and mempool-backed `serial_info` are enabled for multi-queue write-mostly devices in bitmap write-behind mode.

## Dependencies

- Kernel subsystems:
  - Block layer: `gendisk`, `block_device_operations`, bios, queue limits, flush/FUA/prefetch/discard flags, disk events, capacity updates, disk holders, device open by dev_t, block integrity, and `sync_blockdev()`/`invalidate_bdev()`.
  - Kobject/sysfs/procfs/seq_file/poll: sysfs attributes and groups, kobject uevents, `/proc/mdstat`, `kernfs_node` active protection, and dirent notifications.
  - Concurrency primitives: mutexes, spinlocks, RCU, percpu refs, wait queues, workqueues, timers, kthreads, atomics, seqlocks in badblocks, and memory barriers.
  - Memory and I/O context: biosets, mempools, pages, `kmap_local_page()`, noio reclaim scopes, `GFP_NOIO` for metadata I/O.
  - Module infrastructure: `request_module()`, module refcounts, module parameters, exported symbols.
  - User/kernel ABI: `md_p.h`/`md_u.h` metadata and ioctl structs/constants, compat ioctl handling, copy_to/from_user.

- Local MD dependencies:
  - `md.h` supplies `struct mddev`, `struct md_rdev`, `struct md_personality`, flags, helpers like `mdname()`, `mddev_lock()`, `mddev_suspend_and_lock()`, `rdev_for_each*`, `md_is_rdwr()`, `mddev_is_dm()`, `mddev_is_clustered()`, `raid_is_456()`, and recovery constants.
  - `md-bitmap.h` supplies bitmap operation interfaces, bitmap stats, bitmap metadata constants, and predicates such as `md_bitmap_enabled()` and `md_bitmap_registered()`.
  - `md-cluster.h` supplies clustered metadata/resync/bitmap lock operations and clustered-state helpers.
  - Personality modules provide `run`, `free`, `make_request`, `sync_request`, `status`, `size`, `resize`, `check_reshape`, `start_reshape`, `finish_reshape`, `takeover`, `hot_add_disk`, `hot_remove_disk`, `error_handler`, `quiesce`, `prepare_suspend`, and consistency-policy hooks.
  - Bitmap submodules provide `create`, `destroy`, `load`, `flush`, `update_sb`, `get_stats`, `dirty_bits`, `unplug`, `startwrite`, `endwrite`, `start_sync`, `end_sync`, `skip_sync_blocks`, `wait_behind_writes`, and sysfs groups.
  - Cluster submodules provide metadata update locking, resync locking/notification, node joins/leaves, size updates, bitmap locks, and disk-add acknowledgments.

## Risks and Edge Cases

- Lock ordering is critical. Comments explicitly warn not to flush `md_misc_wq` while holding `reconfig_mutex`; sysfs removal is deferred out of `mddev_unlock()` to avoid kobject/sysfs active-reference deadlocks.
- `mddev_suspend()` asserts `reconfig_mutex` is not held because normal I/O may need metadata updates that require that mutex; violating this can deadlock.
- `active_io` and `writes_pending` are percpu refs with carefully timed atomic/percpu transitions. Incorrect ordering can allow I/O during reshape/suspend or mark an array clean while writes are still pending.
- Metadata event-count rules are subtle. `md_update_sb()` may decrement or increment events depending on clean transitions, skip spare superblock writes, repeat on concurrent clean/device changes, and rewrite after failfast metadata errors.
- Superblock validation is data-integrity sensitive. The v1 path protects against trusting stale role data by consulting the freshest superblock when event counters differ by one; changing this can re-add faulty disks incorrectly.
- Metadata/data overlap checks differ by metadata version, external metadata, bitmap placement, bad-block logs, PPL, and new reshape offsets.
- Bitmap fallback in `md_bitmap_create_nosysfs()` may switch bitmap backends based on on-disk bitmap version; failures must restore original `bitmap_id`/`bitmap_ops` consistently.
- Sysfs control handlers accept text commands with optional trailing newlines; some paths use legacy `simple_strtoul()` parsing and have separate overflow checks.
- Rdev remove/re-add and slot changes interact with `remove_and_add_spares()`, `MD_RECOVERY_NEEDED`, sysfs link/unlink, and personality hot-add/remove hooks. The report range ends before the full spare scheduler, so final invariants are cross-chunk.
- Clustered MD paths add external coordination for metadata writes, resync ownership, bitmap locking, and size updates. Local-only reasoning about metadata state is incomplete for clustered arrays.
- `md_do_sync()` throttling and shared-device arbitration rely on `curr_resync` sentinel values, pointer-order yielding, and `resync_wait`. Mistakes here can cause starvation, excess parallel I/O on shared disks, or stalled sync threads.
- `md_write_start()` can block waiting for metadata clean-to-dirty transition; externally managed metadata and read-auto arrays have special cases that can surprise callers.
- `legacy_async_del_gendisk` changes deletion/opening semantics. Stop paths preserve or clear `MD_CLOSING` differently depending on this mode.
- The chunk includes many exported functions but not module init/exit; initialization ordering of `md_misc_wq`, proc entries, sysctl table, block majors, and submodules must be checked later.

## Unresolved Cross-Chunk References

- `rdev_addable()` starts in this chunk but is incomplete at line 10021. Its remaining eligibility checks, return path, and callers are outside this chunk.
- `remove_and_add_spares()` is forward-declared and called in this chunk, but its definition begins after line 10021. The full spare removal/addition policy is outside this chunk.
- `md_start_sync()` is forward-declared and referenced by work initialization, but its full implementation begins after this chunk. This chunk covers `md_do_sync()` but not the scheduler that decides when to register and start sync threads.
- `md_check_recovery()`, `md_reap_sync_thread()`, `md_wait_for_blocked_rdev()`, `md_finish_reshape()`, reboot notifier handling, module init/exit, autodetect implementation, and badblock exported setters are outside this chunk.
- `md_ioctl()` dispatches to helpers defined in this chunk for most operations, but recovery/spare follow-up after those operations depends on later recovery-check code.
- Personality, bitmap, and cluster operation implementations are in other files/modules; this chunk only calls their hooks and records expected contracts.
- Header definitions in `md.h`, `md-bitmap.h`, `md-cluster.h`, `md_p.h`, and `md_u.h` are required to resolve struct fields, flags, enum values, ioctl constants, and helper macros referenced here.


### chunk_9e74ad5131b9_0002 lines 10022-11011

# Chunk Research: chunk_9e74ad5131b9_0002

Source path: `sources/linux/drivers/md/md.c`
Line range: 10022-11011

## Scope

This chunk covers the end of md's recovery and spare-device orchestration, bad-block helpers exported to RAID personalities, reboot/module lifecycle plumbing, clustered-superblock reload handling, non-module boot-time autodetection, module unload, module parameters, and module metadata.

The range begins in the middle of `rdev_addable()`; the initial checks for `rdev->mddev`, `Candidate`, `raid_disk`, and `Faulty` are immediately before this chunk. It ends at module aliases for the MD block-device major.

## APIs And Data Defined

- `md_spares_need_change(struct mddev *mddev)` scans `mddev->disks` under RCU and reports whether any rdev is removable or addable.
- `remove_spares(struct mddev *mddev, struct md_rdev *this)` invokes the personality `hot_remove_disk()` callback for removable rdevs, unlinks removed rdevs from sysfs, records `saved_raid_disk`, sets `raid_disk = -1`, notifies degraded state, and returns a removal count.
- `remove_and_add_spares(struct mddev *mddev, struct md_rdev *this)` combines failed/spare removal with `hot_add_disk()` for addable rdevs, links successful additions in sysfs, emits md events, and marks `MD_SB_CHANGE_DEVS`.
- `md_choose_sync_action(struct mddev *mddev, int *spares)` decides whether the next sync worker should reshape, resume resync, recover using spares, or do nothing.
- `md_start_sync(struct work_struct *ws)` is the queued work function in `mddev->sync_work`; it locks the array, chooses an action, optionally writes bitmap pages, registers an `md_do_sync` thread, resumes suspended I/O, and wakes/announces the sync action.
- `unregister_sync_thread(struct mddev *mddev)` reaps a completed sync thread only when `MD_RECOVERY_DONE` is set.
- `md_should_do_recovery(struct mddev *mddev)` is a predicate for the main md thread: recovery is needed for recovery flags, superblock changes, safemode clean transitions, or immediate safemode completion.
- `md_check_recovery(struct mddev *mddev)` is exported and is the main generic md maintenance loop. It runs bitmap daemon work, handles pending signals by entering immediate safemode, updates superblocks, reaps completed sync threads, clears/sets recovery flags, and queues `mddev->sync_work`.
- `md_reap_sync_thread(struct mddev *mddev)` is exported and finalizes a completed sync/reshape/recovery: unregisters the sync thread, activates spares through `pers->spare_active()`, updates metadata, calls cluster finish/update hooks, clears recovery action flags, emits sysfs/event notifications, and wakes waiters.
- `md_wait_for_blocked_rdev(struct md_rdev *rdev, struct mddev *mddev)` is exported; it notifies rdev state, waits up to five seconds for `rdev_blocked()` to clear, then drops a pending reference.
- `md_finish_reshape(struct mddev *mddev)` is exported; personalities call it after reshape to move every rdev from `new_data_offset` to `data_offset` and adjust usable sectors.
- `rdev_set_badblocks()` and `rdev_clear_badblocks()` are GPL-exported rdev bad-block APIs. They translate logical sectors by either `data_offset` or `new_data_offset`, update `rdev->badblocks`, notify sysfs state/badblock files, and in the set path mark md metadata dirty and wake the md thread.
- `md_notify_reboot()` and `md_notifier` register a high-priority reboot notifier that stops writes and forces safemode for persistent arrays.
- `md_geninit()` creates `/proc/mdstat`.
- `md_init()` is the `subsys_initcall` entry point. It initializes bitmap backends, creates `md_misc_wq`, registers `md` and `mdp` block majors, registers reboot/sysctl hooks, and creates proc state.
- `check_sb_changes()`, `read_rdev()`, and exported `md_reload_sb()` implement clustered metadata reload and reconciliation from another node's superblock.
- Under `#ifndef MODULE`, `detected_devices_mutex`, `all_detected_devices`, `struct detected_devices_node`, `md_autodetect_dev()`, and `md_autostart_arrays()` implement boot-time autodetection and autorun for detected RAID components.
- `md_exit()` is the module exit path: unregisters block majors, reboot/sysctl hooks, wakes mdstat waiters, removes proc state, exports arrays, drops mddev refs, destroys `md_misc_wq`, and exits bitmap support.
- `get_ro()`/`set_ro()` back the `start_ro` module parameter. Additional parameters exposed here are `start_dirty_degraded`, `new_array`, `create_on_open`, `legacy_async_del_gendisk`, and `check_new_feature`.

## Control Flow

Recovery flow is split between the md array thread and workqueue/sync-thread contexts. `md_check_recovery()` is the array-thread entry: it first lets bitmap code do periodic work, converts signals into immediate safemode when appropriate, and returns early unless `md_should_do_recovery()` finds work. If it can take `reconfig_mutex`, it handles read-only arrays specially by reaping or queuing only spare add/remove work. For writable arrays, it handles clustered removals, safemode `set_in_sync()`, metadata writes via `md_update_sb()`, reaps a running completed sync, then sets `MD_RECOVERY_RUNNING` and queues `md_start_sync()` when `MD_RECOVERY_NEEDED` was present and recovery is not frozen.

`md_start_sync()` runs later on `md_misc_wq`. If spare layout may change outside reshape, it suspends the mddev, locks it, and either performs read-only spare cleanup/addition or calls `md_choose_sync_action()`. That decision prefers active reshape, then resumed resync, then add/remove spares and recovery, then delayed user-requested sync/check. When a sync action is valid and the personality has `sync_request`, it registers `md_do_sync` as `mddev->sync_thread`, wakes it, notifies `sync_action`, and emits an md event. Failure paths clear recovery action bits, wake `resync_wait`, optionally notify sysfs, and resume without re-setting `MD_RECOVERY_NEEDED`.

Sync completion flows back through `MD_RECOVERY_DONE`: `md_check_recovery()` calls `unregister_sync_thread()`, which calls `md_reap_sync_thread()` only when completion is visible. `md_reap_sync_thread()` unregisters the thread, optionally activates spares, persists metadata, calls cluster finish/update hooks, clears recovery flags, then sets `MD_RECOVERY_NEEDED` again for a follow-up pass.

Clustered metadata flow starts at exported `md_reload_sb(mddev, nr)`. It locates the rdev by descriptor number, reloads that device's superblock through `read_rdev()`, applies global/device changes through `check_sb_changes()`, then reloads all non-faulty rdevs to refresh their `recovery_offset`. `check_sb_changes()` can resize the array, kick failed candidates, activate spares, mark devices faulty/journal, update `raid_disks`, and start/finish local tracking of a remote reshape.

Initialization and teardown are conventional kernel module flows: `md_init()` unwinds partial init in reverse order on error; `md_exit()` unregisters externally visible hooks first, wakes poll/select waiters, removes `/proc/mdstat`, exports arrays, and tears down the workqueue/bitmap support.

## State And Data Effects

- `mddev->recovery` is the main state machine in this chunk. Bits set/cleared include `MD_RECOVERY_NEEDED`, `RUNNING`, `DONE`, `INTR`, `SYNC`, `RECOVER`, `LAZY_RECOVER`, `RESHAPE`, `REQUESTED`, `CHECK`, `FROZEN`, and `MD_RESYNCING_REMOTE`.
- `mddev->sb_flags` is used to request superblock persistence, especially `MD_SB_CHANGE_DEVS`, `MD_SB_CHANGE_PENDING`, and clean-state changes after bad-block updates.
- Rdev state changes include `raid_disk`, `saved_raid_disk`, `recovery_offset`, `data_offset`, `new_data_offset`, `sectors`, `sb_page`, `sb_loaded`, and flags such as `Faulty`, `Journal`, `Candidate`, `ClusterRemove`, `Blocked`, `In_sync`, `AutoDetected`, `ExternalBbl`, and `Bitmap_sync`.
- Sysfs/proc/user-visible state is updated through `sysfs_link_rdev()`, `sysfs_unlink_rdev()`, `sysfs_notify_dirent_safe()` for degraded/action/completed/rdev badblock state, `/proc/mdstat`, md events, and module parameters.
- Global lifecycle state includes `md_misc_wq`, `mdp_major`, `raid_table_header`, `md_notifier`, `all_mddevs`, `md_unloading`, `all_detected_devices`, and `pending_raid_disks`.
- Locking visible in the chunk uses RCU for rdev scans, `reconfig_mutex` via mddev lock helpers, `all_mddevs_lock` for the global mddev list, `detected_devices_mutex` for boot autodetect nodes, spinlocking around `set_in_sync()`, and wait queues `resync_wait`, `mddev->sb_wait`, rdev `blocked_wait`, and `md_event_waiters`.

## Dependencies

- Personality callbacks from `struct md_personality` drive array-specific behavior: `hot_add_disk`, `hot_remove_disk`, `check_reshape`, `sync_request`, `spare_active`, `resize`, `update_reshape_pos`, `start_reshape`, and `finish_reshape`.
- Bitmap operations are reached through `md_bitmap_enabled()` and `mddev->bitmap_ops`, especially `daemon_work`, `write_all`, and `update_sb`.
- Cluster behavior depends on `mddev_is_clustered()` and `struct md_cluster_operations` callbacks such as `resync_finish`, `update_size`, and `resync_status_get`.
- Metadata parsing depends on `super_types[mddev->major_version].load_super()`, `alloc_disk_sb()`, `struct mdp_superblock_1`, feature bits like `MD_FEATURE_RECOVERY_OFFSET` and `MD_FEATURE_RESHAPE_ACTIVE`, and uapi role constants such as `MD_DISK_ROLE_FAULTY`, `MD_DISK_ROLE_JOURNAL`, and `MD_DISK_ROLE_SPARE`.
- Kernel infrastructure dependencies include workqueues, kthreads via `md_register_thread()`/`md_unregister_thread()`, notifier blocks, sysctl registration, blkdev major registration, procfs creation/removal, module parameters, RCU lists, wait queues, and kernel memory allocation.
- Boot autodetect depends on earlier `md_import_device()`, `pending_raid_disks`, and `autorun_devices()`, which are outside this chunk.

## Risks And Invariants

- `MD_RECOVERY_RUNNING` is used as both "sync thread running" and "sync work about to start" state. Ordering matters: `md_check_recovery()` sets it before clearing `MD_RECOVERY_NEEDED` to avoid transient sysfs `sync_action` confusion.
- `md_start_sync()` deliberately resumes with `__mddev_resume(mddev, false)` after work triggered by `MD_RECOVERY_NEEDED`; changing this to a resume path that re-flags recovery can retrigger the loop described in the nearby bug comment.
- Spares must not be removed while a sync thread is active when operating on a specific rdev. `remove_and_add_spares()` has an early guard for this.
- Read-only arrays may remove failed devices and re-add already-in-sync devices, but must not start general sync work. `md_start_sync()` and `md_check_recovery()` both have read-only branches that preserve this policy.
- `remove_spares()` depends on `pers->hot_remove_disk()` returning zero for success; `remove_and_add_spares()` depends on `pers->hot_add_disk()` returning zero for success. Misinterpreting these callback conventions would invert hotplug behavior.
- `read_rdev()` temporarily swaps `rdev->sb_page`; on load failure it must restore the old page and `sb_loaded` state, while on success it releases the old page. This path is sensitive to page lifetime and superblock reload errors.
- Clustered role reconciliation can kick devices, activate spares, mark devices faulty, resize arrays, and start/finish reshape based on remote metadata. It assumes the loaded superblock role table matches local `desc_nr` values.
- `rdev_set_badblocks()` treats badblock-set failure as serious enough to call `md_error()`. It also ignores new badblocks on already faulty rdevs to avoid metadata-update deadlocks with external management.
- `md_notify_reboot()` uses `mddev_trylock()` under a global-list iteration pattern that drops and reacquires `all_mddevs_lock`; reference handling through `mddev_get()` and `mddev_put_locked()` is the invariant that keeps entries alive across the unlocked section.
- `md_exit()` destroys `md_misc_wq` after exporting arrays because mddev destruction may be scheduled on that workqueue. Reordering teardown around array export, workqueue destruction, or mddev refs can strand cleanup work.
- Init error unwind calls `md_llbitmap_exit()` after a successful `md_llbitmap_init()`, while the visible module-exit path only calls `md_bitmap_exit()`. Whether llbitmap teardown is nested under `md_bitmap_exit()` or missing is a cross-chunk/file lifecycle point to verify.

## Unresolved Cross-Chunk References

- The beginning of `rdev_addable()` and all of `rdev_removeable()`/`rdev_is_spare()` are before line 10022; this chunk only sees the latter part of the addable policy.
- Core helpers called here but defined earlier in `md.c` include `mddev_suspend()`, `__mddev_resume()`, `md_update_sb()`, `set_in_sync()`, `update_raid_disks()`, `export_array()`, `__md_stop_writes()`, `md_import_device()`, `autorun_devices()`, and `add_named_array()`.
- Sync engine internals are outside this chunk: `md_do_sync()`, `md_done_sync()`, `md_sync_error()`, sync min/max handling, and how personalities implement `sync_request`.
- Personality implementations live in other files such as `raid1.c`, `raid10.c`, `raid5.c`, `raid0.c`, and `md-linear.c`; callback side effects cannot be fully resolved from this chunk.
- Bitmap implementations are outside this chunk (`md-bitmap.c`, `md-llbitmap.c`, and related headers), so the exact persistence and daemon-work behavior behind `bitmap_ops` is external.
- Cluster operations are implemented in `md-cluster.c`; this chunk only shows call sites for metadata reload, remote reshape, resync finish, and size update.
- Module init relies on definitions of `md_bitmap_init()`, `md_llbitmap_init()`, `md_probe()`, `raid_table`, and block-device probing paths outside this range.
- The non-module boot autodetection block is compiled out for module builds; its call sites, especially partition scanning that calls `md_autodetect_dev()`, are outside this chunk.

