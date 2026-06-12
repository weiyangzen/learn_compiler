# Research: sources/linux/fs/resctrl/ctrlmondata.c

## Purpose
This file implements the resctrl user-visible data paths for allocation schemata, monitoring data reads, MBA MBps event selection, and I/O allocation controls. It parses writes to kernfs files such as `schemata`, `mba_MBps_event`, `io_alloc`, and `io_alloc_cbm`, validates them against resource capabilities, stages new control values in per-domain configuration, and commits updates through architecture callbacks.

## Important APIs and Data Structures
- `struct rdt_parse_data` carries the CLOSID, current `enum rdtgrp_mode`, and string buffer while parsing domain assignments.
- `rdtgroup_schemata_write()` and `rdtgroup_schemata_show()` are the main write/read callbacks for group allocation state.
- `parse_cbm()`, `cbm_validate()`, `parse_bw()`, and `bw_validate()` validate cache bitmasks and memory bandwidth values.
- `resctrl_find_domain()` searches sorted domain lists and can return insertion position.
- `mon_event_read()` prepares `struct rmid_read` and dispatches counter reads on an appropriate CPU or directly for any-CPU events.
- `rdtgroup_mondata_show()` formats monitor counter values, including fixed-point events.
- `resctrl_io_alloc_*()` exposes the cache I/O allocation feature and its dedicated CLOSID/CBM state.

## Control Flow
`rdtgroup_schemata_write()` requires a trailing newline, locks the live group through `rdtgroup_kn_lock_live()`, rejects pseudo-locked groups, clears staged configs, then processes each `RESOURCE:domain=value;...` line. `rdtgroup_parse_resource()` resolves a `resctrl_schema`, and `parse_line()` walks control domains to parse each domain/value pair. Cache resources use `parse_cbm()` and MBA resources use `parse_bw()`. After all lines parse, non-MBA-software-controller resources are committed with `resctrl_arch_update_domains()`. If the group is in pseudo-lock setup mode, the staged CBM becomes `rdtgrp->plr` input and `rdtgroup_pseudo_lock_create()` is invoked.

Monitor reads start in `rdtgroup_mondata_show()`, which obtains `struct mon_data` from `kernfs_node->priv`, resolves a resource/domain, and calls `mon_event_read()`. The read path chooses direct execution, `smp_call_function_any()`, or `smp_call_on_cpu()` depending on event flags and nohz_full CPU selection. Errors are converted to user-visible strings such as `Error`, `Unavailable`, or `Unassigned`; floating-point events are printed via `print_event_value()`.

I/O allocation writes toggle a hardware feature through `resctrl_io_alloc_write()`. Enabling reserves the highest supported CLOSID, initializes its CBMs with `resctrl_io_alloc_init_cbm()`, then calls `resctrl_arch_io_alloc_enable()`. `resctrl_io_alloc_cbm_write()` parses domain-specific or `*` global CBM updates for that reserved CLOSID and keeps CDP peer CBMs synchronized.

## Dependencies
This file depends heavily on `internal.h` contracts, the global `resctrl_schema_all` list, `rdtgroup_mutex`, `rdt_last_cmd_*()` status reporting, CLOSID helpers from `rdtgroup.c`, pseudo-lock helpers from `pseudo_lock.c`, monitor event state from `monitor.c`, and architecture callbacks such as `resctrl_arch_update_domains()`, `resctrl_arch_get_config()`, `resctrl_arch_mon_ctx_alloc()`, and RMID read APIs.

## Integration Points
The callbacks are referenced by the `res_common_files` table in `rdtgroup.c`, which attaches them to kernfs files. Schemata writes feed staged config state consumed by architecture-specific update code. Monitor reads integrate with per-file `struct mon_data` allocated when `mon_data` directories are built. The pseudo-lock setup path is coordinated with `rdtgroup_mode_write()` and `rdtgroup_pseudo_lock_create()`. I/O allocation integrates with the info files that expose `io_alloc` and `io_alloc_cbm`.

## Risks
Parsing is strict and stateful: missing newlines, duplicate domains, unsupported resources, bad separators, non-contiguous masks, or invalid MBA ranges cause write failure. Staged configuration must always be cleared on exit to avoid stale updates. Pseudo-lock setup mutates `rdtgrp->plr` and `d->plr` during parsing, so failed creation needs careful cleanup downstream. Monitoring reads depend on online CPU/domain state and may return unavailable or error strings even when the file exists.

## Test and Build Signals
Build coverage depends on resctrl filesystem support and architecture-provided resctrl callbacks. Runtime signals include successful reads/writes of `schemata`, `mon_data/*/*`, `mba_MBps_event`, `info/*/io_alloc`, and `info/*/io_alloc_cbm`. Useful negative tests include malformed schemata lines, invalid CBMs, MBA out-of-range values, pseudo-lock overlap attempts, toggling `io_alloc` when unsupported, and reading monitor data when domains or assigned MBM counters are unavailable.
