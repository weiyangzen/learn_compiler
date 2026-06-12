# Research: sources/linux/drivers/block/drbd/drbd_proc.c

## Purpose

This file implements DRBD's `/proc` status rendering. It converts live device, connection, resync, and verify state into the text format exposed through `seq_file`, including the familiar single-line status summary and the progress bar/time-to-finish output during sync or online verify.

## Important APIs/Data Structures

- Global entry handle: `struct proc_dir_entry *drbd_proc`.
- Output helpers:
  - `seq_printf_with_thousands_grouping(struct seq_file *seq, long v)`: prints rates like `6,345` for readability.
  - `drbd_get_syncer_progress(...)`: computes total work, remaining work, and per-mille completion from device state.
  - `drbd_syncer_progress(...)`: emits the progress bar, percent complete, ETA, current/short-term/long-term speeds, and optional sector-position detail.
- Main export:
  - `int drbd_seq_show(struct seq_file *seq, void *v)`: iterates all DRBD devices and prints the top-level `/proc` view.

Important file-local data dependencies visible in formatting:

- `union drbd_dev_state state`
- `struct drbd_device`
- `struct net_conf`
- runtime counters such as `send_cnt`, `recv_cnt`, `writ_cnt`, `read_cnt`, `al_writ_cnt`, `bm_writ_cnt`
- resync/verify fields such as `rs_total`, `rs_failed`, `ov_left`, `rs_mark_time`, `rs_mark_left`, `rs_start`, `rs_paused`, and `bm_resync_fo`

## Control Flow

`drbd_seq_show()` prints a version banner first, then enters an RCU read-side iteration over `drbd_devices`. For each device it:

- reads `device->state` and derives human-readable connection, role, and disk-state strings;
- special-cases an entirely unconfigured volume (`C_STANDALONE`, `D_DISKLESS`, secondary role);
- otherwise prints a dense status line containing protocol letter, suspension flags, request counters, epoch count, write-ordering mode, and out-of-sync volume;
- appends progress details through `drbd_syncer_progress()` when the connection state indicates sync or verify;
- optionally appends LRU/activity-log statistics and blocked-on-activity-log detail when `drbd_proc_details` enables more verbose output.

`drbd_syncer_progress()` itself first delegates percentage computation to `drbd_get_syncer_progress()`, then renders:

- a 20-character progress bar;
- a `sync'ed:` or `verified:` label;
- transferred/remaining totals in K or M;
- finish time estimate derived from rolling marks;
- short-term and long-term speed figures;
- optional target sync rate and bitmap/sector-position detail in verbose mode.

## Dependencies

- Procfs and seq-file infrastructure: `<linux/proc_fs.h>`, `<linux/seq_file.h>`, `seq_printf`, `seq_puts`, `seq_putc`.
- DRBD core runtime structures and helpers from `drbd_int.h` and `<linux/drbd.h>`, including:
  - device iteration via `idr_for_each_entry(&drbd_devices, ...)`
  - state-string helpers like `drbd_conn_str`, `drbd_role_str`, `drbd_disk_str`
  - bitmap helpers such as `drbd_bm_total_weight()` and `drbd_bm_bits()`
  - local-disk acquisition via `get_ldev_if_state()` / `put_ldev()`
- Kernel concurrency/time primitives: `rcu_read_lock`, `atomic_read`, `jiffies`, `HZ`, `unlikely`, `likely`.

## Integration Points

- This file is the human-facing diagnostics layer for DRBD. Operators reading `/proc/drbd` consume the formatted state that `drbd_seq_show()` assembles.
- It integrates resync and online-verify internals by reading counters and bitmap progress directly from `struct drbd_device`.
- The optional detail sections tie into DRBD's activity log and resync LRU statistics through `lc_seq_printf_stats()`.
- The version header integrates protocol/build identity through `REL_VERSION`, `GENL_MAGIC_VERSION`, `PRO_VERSION_MIN`, `PRO_VERSION_MAX`, and `drbd_buildtag()`.

## Risks

- The status output is snapshot-like but not fully atomic. It reads many counters under RCU and atomics, so mixed-generation values are possible during heavy state churn.
- Progress/ETA logic explicitly handles races where `bits_left > rs_total`, which indicates the code expects transient inconsistencies during state transitions.
- The output format is dense and positional. User-space tools that scrape `/proc/drbd` are vulnerable to formatting changes even if semantics stay the same.
- Rate and percent calculations are careful about overflow, but the file still relies on assumptions about bitmap size and `unsigned long` width documented in comments.

## Test/Build Signals

- Compile-time signal: `typecheck(unsigned long, device->rs_total)` forces a build break if the `rs_total` type changes incompatibly.
- Runtime safety signal: overflow avoidance and divide-by-zero guards are explicit in the percentage and ETA calculations.
- Configuration signal: `drbd_proc_details` gates additional detail levels, which implies multiple expected output variants.
- No standalone tests are present in this file. The main validation signals are successful kernel build, correct `/proc` rendering, and plausible sync/verify statistics during runtime.
