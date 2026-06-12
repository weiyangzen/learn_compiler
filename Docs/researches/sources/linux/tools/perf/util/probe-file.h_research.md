# Research: sources/linux/tools/perf/util/probe-file.h

## Purpose
`probe-file.h` declares the tracefs and probe-cache interface implemented by `probe-file.c`. It exposes how perf opens probe event files, reads active probe definitions, writes/deletes events, persists resolved probe commands, scans SDT notes, and checks kernel tracefs feature support.

## Important APIs/data structures
`struct probe_cache_entry` stores a cached perf-probe command (`spev`), its parsed `perf_probe_event`, SDT status, and a list of associated trace-probe commands. `struct probe_cache` owns the cache fd and entry list. `enum probe_type` describes tracefs type suffix availability. Flags `PF_FL_UPROBE` and `PF_FL_RW` select uprobe and read-write open modes. The `for_each_probe_cache_entry` macro provides list traversal.

## Control flow
Callers open tracefs files with `probe_file__open` or `probe_file__open_both`, inspect names with `probe_file__get_namelist`, add events with `probe_file__add_event`, and delete filtered names with `probe_file__del_strlist`. Cache users call `probe_cache__new`, search or add entries, optionally scan SDT notes, commit updates, and delete the cache object.

## Dependencies
The header depends on `probe-event.h`, Linux list infrastructure through included structures, `strlist`, and `strfilter`. Most declarations are gated by `HAVE_LIBELF_SUPPORT`; without libelf, only stub cache creation/deletion definitions remain.

## Integration points
The file is used by perf probe command handling, DWARF probe resolution, SDT discovery, and tracefs feature selection. It bridges `perf_probe_event` and `probe_trace_event` data from `probe-event.h` to actual filesystem state and build-id cache files.

## Risks
Conditional compilation changes the API surface substantially. Callers must tolerate `probe_cache__new` returning `NULL` when libelf support is unavailable. File descriptors returned by open helpers must be closed by callers, while cache objects must be released through `probe_cache__delete`.

## Test/build signals
Builds should cover libelf-enabled and libelf-disabled configurations. Runtime checks include opening kprobe/uprobe files, creating and committing cache entries, parsing cached trace commands, and probing feature helpers on representative tracefs versions.
