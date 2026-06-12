# Research: sources/linux/block/blk-cgroup-fc-appid.c

## Purpose
This file adds a small Fibre Channel application-ID helper API on top of blk-cgroup. It lets callers associate an FC application identifier string with a blkcg identified by cgroup ID and later retrieve that identifier from a bio's blkcg association.

## Important APIs/Data Structures
- `blkcg_set_fc_appid(char *app_id, u64 cgrp_id, size_t app_id_len)` resolves a cgroup ID to the blkcg attached to the I/O controller and stores the FC application ID into `blkcg->fc_app_id`.
- `blkcg_get_fc_appid(struct bio *bio)` returns the FC application ID string for the bio's associated blkcg, or `NULL` if none is present.
- The implementation relies on the `fc_app_id` field declared in `struct blkcg` under `CONFIG_BLK_CGROUP_FC_APPID`.

## Control Flow
The setter first validates the provided length against `FC_APPID_LEN`, resolves the cgroup from its numeric ID, then resolves the I/O controller css with `cgroup_get_e_css(..., &io_cgrp_subsys)`. If that css exists, it converts it to a `struct blkcg`, copies the application ID into the fixed-size field with `strscpy()`, and releases both css and cgroup references. The getter is much simpler: it checks whether the bio already has a `bi_blkg` and whether the stored string is non-empty, then returns the stored pointer.

## Dependencies
The file includes only `blk-cgroup.h`, but through that header it depends on the cgroup core, `io_cgrp_subsys`, `struct blkcg`, and bio blkcg association rules. It relies on `cgroup_get_from_id()`, `cgroup_get_e_css()`, `css_to_blkcg()`, `css_put()`, and `cgroup_put()` from the cgroup subsystem.

## Integration Points
This code is a narrow extension of the blk-cgroup core rather than an independent subsystem. Producers can tag a blkcg once using the cgroup ID, and later block-layer or transport code that only sees a bio can query the tag through `blkcg_get_fc_appid()`.

## Risks
The file intentionally accepts a race when setting `fc_app_id`; the comment notes that some in-flight I/O may observe the old or empty ID. That may be acceptable for FC metadata propagation, but it means the API is not a strict synchronization point. The use of a fixed-size string field also means callers must provide a sensible `app_id_len` and should not expect any dynamic allocation or truncation beyond `strscpy()` semantics.

## Test/Build Signals
Build signals are successful compilation when `CONFIG_BLK_CGROUP_FC_APPID` exposes the `fc_app_id` field in `struct blkcg`, plus the exported symbols for external callers. Runtime signals are correct `-EINVAL`, `-ENOENT`, or propagated cgroup lookup errors from the setter, and successful retrieval of a non-empty ID through bios that already carry `bi_blkg`.
