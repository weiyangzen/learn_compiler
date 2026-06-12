# Research: sources/linux/tools/perf/util/build-id.c

## Purpose
Implements perf build-id formatting, session build-id table writing, build-id cache lookup/list/add/remove, and caching DSOs touched by a session.

## Important APIs/data structures
- Core helpers: `build_id__init`, `build_id__snprintf`, `build_id__is_defined`, `sysfs__snprintf_build_id`, and `filename__snprintf_build_id`.
- Cache helpers include `build_id_cache__linkname`, `origname`, `cachedir`, `list_all`, `complement`, `add`, `remove_s`, and `cached`.
- Session helpers write/read/cache build-id tables across host and guest machines.

## Control flow
Samples mark hit DSOs via IP and callchain maps. Writing walks host/guest machines and emits hit DSO build-id records. Cache listing walks `.build-id/xx/yyyy...` directories, optionally validates ids against current files, and complements partial ids. Cache add creates a canonical directory, copies/links ELF/kallsyms/debug files, creates the `.build-id` symlink, and optionally updates SDT probe cache.

## Dependencies
Depends on perf DSO/machine/session/thread/map/symbol infrastructure, namespace helpers, filesystem utilities, ELF build-id readers, optional debuginfod and SDT probe support.

## Integration points
Used by perf record/report/inject/archive flows to preserve symbol resolution across machines and time. Build-id cache layout is shared with other perf tools.

## Risks
Heavy filesystem and namespace interaction: symlink races, stale cache entries, build-id mismatches, guest root handling, and debug file discovery can all affect results. Cache operations are disabled by `disable_buildid_cache()` but table writing is separate. Optional debuginfod can introduce network/delay behavior when enabled at build time.

## Test/build signals
Signals include successful build-id read from sysfs/files, valid table records in perf data, cache add/list/remove behavior, partial-id completion, and no regressions with namespaces, kallsyms, vdso, debug files, and guest machines.
