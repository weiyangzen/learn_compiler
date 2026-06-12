# Research: sources/linux/drivers/md/dm-path-selector.h

## Purpose
`dm-path-selector.h` defines the interface between the multipath target and path selector algorithms. It describes selector instances, selector type callbacks, feature flags, and registry functions.

## Important APIs/Data Structures
`struct path_selector` holds a selector type pointer and selector-private context. `struct path_selector_type` names the selector module, advertises table/status argument counts and feature flags, and supplies callbacks for create/destroy, add path, select path, fail/reinstate path, status, start I/O, and end I/O. `DM_PS_USE_HR_TIMER` requests higher precision I/O timing for BIO-based multipath.

## Control Flow
Multipath creates one selector instance per priority group through `create()`, adds paths with `add_path()`, calls `select_path()` for I/O dispatch, reports path failures and reinstatements, emits status through `status()`, and optionally accounts I/O through `start_io()` and `end_io()`. Registry functions acquire and release selector types by name.

## Dependencies
The header includes `linux/device-mapper.h` for status types and `dm-mpath.h` for `struct dm_path`. Actual implementations depend on the registry in `dm-path-selector.c`.

## Integration Points
This is the primary ABI-like in-kernel contract used by multipath and selector modules. Selector feature bits influence multipath timing behavior, especially whether BIO paths use high-resolution timestamps for accounting.

## Risks
Selectors must implement callbacks consistently with their advertised argument counts and feature flags. Returning `NULL` from `select_path()` signals no available path and drives multipath queue/fail behavior. Incorrect start/end I/O accounting can skew selector decisions.

## Test/Build Signals
Build signals include selector modules compiling against this header and resolving registry functions. Runtime signals include correct table parsing for selector-specific arguments, status output matching `table_args`/`info_args`, and expected path choice changes after fail/reinstate and I/O completion callbacks.
