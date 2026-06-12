# Research: sources/linux/drivers/md/raid5-log.h

## Purpose
This header defines the RAID5 log/cache interface used by the RAID5 personality. It declares the r5l journal, r5c write-back cache, and PPL entry points, then provides inline dispatch helpers that let RAID5 code treat journal logging and partial parity log modes through one API.

## Important APIs/Data Structures
- r5l journal lifecycle and I/O APIs: `r5l_init_log`, `r5l_exit_log`, `r5l_start`, `r5l_write_stripe`, `r5l_write_stripe_run`, `r5l_flush_stripe_to_raid`, `r5l_stripe_write_finished`, `r5l_handle_flush_request`, `r5l_quiesce`, `r5l_log_disk_error`, and `r5l_wake_reclaim`.
- r5c cache APIs: `r5c_is_writeback`, `r5c_try_caching_write`, `r5c_finish_stripe_write_out`, `r5c_release_extra_page`, `r5c_use_extra_page`, `r5c_handle_cached_data_endio`, `r5c_cache_data`, `r5c_make_stripe_write_out`, `r5c_flush_cache`, `r5c_check_stripe_cache_usage`, `r5c_check_cached_full_stripe`, `r5c_update_on_rdev_error`, and `r5c_big_stripe_cached`.
- PPL APIs: `ppl_init_log`, `ppl_exit_log`, `ppl_write_stripe`, `ppl_write_stripe_run`, `ppl_stripe_write_finished`, `ppl_modify_log`, `ppl_quiesce`, and `ppl_handle_flush_request`.
- Sysfs entries declared here are `r5c_journal_mode` and `ppl_write_hint`.
- Inline feature checks are `raid5_has_log` for `MD_HAS_JOURNAL` and `raid5_has_ppl` for `MD_HAS_PPL`.

## Control Flow
- `log_init` chooses journal initialization when a journal device is supplied, chooses PPL initialization when the caller requests PPL, and otherwise leaves logging disabled.
- `log_stripe` is the central write dispatch. With `conf->log`, it sends normal write-out stripes to `r5l_write_stripe`, sends trapped caching-phase stripes to `r5c_cache_data`, and waits if an extra page is still needed. Without `conf->log`, it dispatches to `ppl_write_stripe` when PPL is enabled. If no logging path can handle the stripe, it returns `-EAGAIN`.
- `log_stripe_write_finished`, `log_write_stripe_run`, `log_flush_stripe_to_raid`, `log_handle_flush_request`, `log_quiesce`, `log_exit`, and `log_modify` mirror the same selection logic for completion, submission, flush, lifecycle, and device-change paths.
- The inline helpers are intentionally thin: they inspect `conf->log` and MD flags, then delegate to the implementation in `raid5-cache.c` or the PPL implementation.

## Dependencies
- Depends on MD and RAID5 types supplied by includers: `struct r5conf`, `struct r5l_log`, `struct md_rdev`, `struct stripe_head`, `struct stripe_head_state`, `struct raid5_percpu`, `struct bio`, and `struct md_sysfs_entry`.
- Uses MD flags `MD_HAS_JOURNAL` and `MD_HAS_PPL`.
- Uses stripe state bits such as `STRIPE_R5C_CACHING` and `STRIPE_LOG_TRAPPED`, and the `waiting_extra_page` field in `stripe_head_state`.
- Declares `ops_run_partial_parity`, which connects partial parity work with RAID5 stripe operations.

## Integration Points
- Included by RAID5 implementation code that needs to log stripes, handle flushes, quiesce logging, and initialize or tear down journal/PPL support.
- Bridges `raid5-cache.c` journal/cache code and PPL code behind a common inline API.
- The dispatch helpers encode priority: an actual journal object in `conf->log` takes precedence over PPL flag checks.
- `log_modify` only forwards to PPL, because the r5l journal-device lifecycle is handled through separate initialization and exit paths.

## Risks
- Dispatch depends on the consistency of `conf->log`, `MD_HAS_JOURNAL`, and `MD_HAS_PPL`; stale flags or a cleared log pointer can route writes incorrectly.
- `log_stripe` has nuanced behavior for write-back caching: a stripe in caching phase only logs data if `STRIPE_LOG_TRAPPED` is set, otherwise it falls through to `-EAGAIN`.
- `log_flush_stripe_to_raid` maps PPL to `ppl_write_stripe_run`, not a separate flush function, so callers must rely on this abstraction rather than assuming identical semantics across log types.
- Because helpers are inline, changes to conditions can affect multiple RAID5 call sites at compile time and should be reviewed with the full stripe state machine in mind.

## Test/Build Signals
- Build validation comes from compiling RAID5 code against both journal/cache and PPL implementations with all declared symbols available.
- Functional tests should cover arrays with no log, r5l journal, write-back cache, and PPL, ensuring each inline dispatch path returns the expected result and invokes the correct backend.
- Flush, quiesce, exit, and write-finished tests should verify that behavior remains correct when `conf->log` is present, when only `MD_HAS_PPL` is set, and when neither logging mode is active.
