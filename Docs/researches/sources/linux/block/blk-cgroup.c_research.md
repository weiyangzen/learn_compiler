# Research: sources/linux/block/blk-cgroup.c

## Purpose
This file is the implementation of the block cgroup core. It creates and destroys blkcg-to-queue associations (`blkcg_gq` / blkg), manages per-policy activation and teardown, maintains per-blkg I/O statistics and throttling delay state, provides cgroup file callbacks, and attaches bios to the correct blkcg context.

## Important APIs/Data Structures
- Global objects `blkcg_root`, `blkcg_root_css`, `blkcg_policy[]`, and `io_cgrp_subsys` define the block controller's root state and cgroup-subsystem registration.
- Blkg lifetime is handled through `blkg_alloc()`, `blkg_create()`, `blkg_destroy()`, `blkg_destroy_all()`, `blkg_release()`, and `blkg_free_workfn()`.
- Policy lifecycle is handled by `blkcg_policy_register()`, `blkcg_policy_unregister()`, `blkcg_activate_policy()`, and `blkcg_deactivate_policy()`.
- Statistics and reporting paths include `__blkcg_rstat_flush()`, `blkcg_fill_root_iostats()`, `blkcg_print_stat()`, `blkcg_print_blkgs()`, and `__blkg_prfill_u64()`.
- Delay/throttling paths include `blkcg_add_delay()`, `blkcg_schedule_throttle()`, `blkcg_maybe_throttle_current()`, and the internal `blkcg_scale_delay()` / `blkcg_maybe_throttle_blkg()`.
- Bio association paths include `bio_associate_blkg_from_css()`, `bio_associate_blkg()`, `bio_clone_blkg_association()`, and `blk_cgroup_bio_start()`.

## Control Flow
When the I/O cgroup subsystem comes up, `io_cgrp_subsys` wires this file's callbacks into cgroup lifecycle events. `blkcg_css_alloc()` allocates a new `struct blkcg`, creates its per-CPU lockless stat lists, and allocates any registered per-cgroup policy data. Per-disk setup later calls `blkcg_init_disk()`, which waits for previous shared-queue teardown, allocates the root blkg, and installs it on the queue. Additional blkgs are created lazily when configuration or I/O needs them: `blkg_conf_prep()` parses a `MAJ:MIN` cgroup-file target, opens the block device, creates missing ancestor blkgs from the root downward with `blkg_alloc()` / `blkg_create()`, and returns with queue locking held. Policy activation freezes the queue, walks all existing blkgs, allocates and initializes one per-policy datum for each, then sets the queue's policy-enabled bit; deactivation performs the reverse under the same locking regime. On the hot I/O path, `bio_associate_blkg()` chooses a css from either the current task or an existing bio association, resolves the closest live blkg, and stores a reference in the bio; later `blk_cgroup_bio_start()` accounts bytes and I/Os into per-CPU iostat slots and queues the slot into the blkcg's lockless flush list. Throttling controllers can accumulate delay with `blkcg_add_delay()` and request a task-level check through `blkcg_schedule_throttle()`, after which `blkcg_maybe_throttle_current()` runs on return to userspace and sleeps based on the maximum inherited delay up the blkg hierarchy. Destruction is staged: `blkcg_css_offline()` blocks further writeback association, `blkcg_unpin_online()` eventually triggers `blkcg_destroy_blkgs()`, and `blkcg_css_free()` finally tears down per-policy data and frees the blkcg object.

## Dependencies
The file depends on cgroup core APIs, block queue and disk lifetime management, writeback integration, request-queue freezing, PSI accounting, delay/scheduler primitives, radix trees, per-CPU lists, seq_file reporting, and block throttle/ioprio policy glue. Optional behavior is compiled in for `CONFIG_BLK_CGROUP_PUNT_BIO`, `CONFIG_CGROUP_WRITEBACK`, and default-hierarchy stats flushing.

## Integration Points
This is the central coordinator for blk-cgroup-aware block I/O. `bio.c` calls into it during bio initialization and completion; policy modules such as BFQ register themselves here; cgroup files and policy-specific configuration parsing rely on its `blkg_conf_*` helpers; writeback and throttling code use its online pinning and delay APIs. The file also bridges root-level disk stats with cgroup-visible reporting so the root cgroup can reuse the same formatting paths as non-root groups.

## Risks
The code spans several difficult domains at once: queue locking, RCU lifetimes, delayed work teardown, cgroup destruction ordering, and asynchronous I/O accounting. The `blkg` lifecycle is especially sensitive because references can be acquired on the hot path while destruction is walking parents and punting bios to root. Delay throttling also deliberately defers actual sleeping until return to userspace, which is efficient but easy to misunderstand if a caller expects immediate backpressure.

## Test/Build Signals
Build signals include successful registration of `io_cgrp_subsys`, compilation of optional punt-bio and writeback branches, and exported policy/bio-association helpers. Runtime signals are creation of root blkgs during disk setup, working cgroup `stat` output, successful policy activation on live queues, correct per-bio accounting through `BIO_CGROUP_ACCT`, and observable throttling only when delay has been accumulated.
