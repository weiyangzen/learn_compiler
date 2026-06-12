# Research: sources/linux/tools/perf/util/probe-file.c

## Purpose
`probe-file.c` operates on tracefs/debugfs `kprobe_events`, `uprobe_events`, and perf probe cache files. It opens trace event control files, reads and deletes active probe definitions, writes synthesized probe commands, persists probe cache entries under build-id cache directories, scans SDT notes from ELF files, and detects tracefs probe feature availability from `README`.

## Important APIs/data structures
Public entry points include `open_trace_file`, `probe_file__open`, `probe_file__open_both`, `probe_file__get_namelist`, `probe_file__get_rawlist`, `probe_file__add_event`, `probe_file__get_events`, `probe_file__del_strlist`, `probe_cache__new`, `probe_cache__add_entry`, `probe_cache__scan_sdt`, `probe_cache__commit`, `probe_cache__purge`, `probe_cache__delete`, `probe_cache__filter_purge`, `probe_cache__find`, `probe_cache__find_by_name`, `probe_cache__show_all_caches`, and feature probes such as `kretprobe_offset_is_supported`. Internal `probe_cache_entry` instances hold one perf-probe command plus a `strlist` of synthesized trace-probe commands.

## Control flow
Tracefs operations start by building a path from `tracing_path_mount()` and opening `kprobe_events`, `uprobe_events`, or `README`. Raw event lists are read through a duplicated fd and converted to `strlist` entries; name lists parse each trace command and optionally include group names. Add/delete operations synthesize command strings and write them back to tracefs, respecting `probe_event_dry_run` for additions.

Cache operations allocate a `probe_cache`, resolve a target to a build-id cache directory, open the `probes` cache file, then load entries. Cache records begin with `#` for ordinary probes or `%` for SDT probes, followed by trace-probe command lines. `probe_cache__add_entry` replaces matching entries, converts each trace event to command text, and appends it. `probe_cache__commit` truncates the file and writes each entry with rollback via `ftruncate` if a partial write occurs. SDT scanning reads notes, builds `sdt_PROVIDER:NAME` entries, parses operands, handles ARM64 stack operand splitting, and records uprobe commands.

## Dependencies
This file depends on tracefs/debugfs path APIs, build-id cache helpers, namespace switching, `strlist`, `strfilter`, ELF/SDT support, string buffers, probe event parsing/synthesis, and architecture register operand parsing. Large parts are available only when `HAVE_LIBELF_SUPPORT` and `HAVE_GELF_GETNOTE_SUPPORT` are present.

## Integration points
It is the persistence and tracefs boundary for perf probe. Probe conversion code feeds it `probe_trace_event` objects. Cache lookup is used to avoid repeated DWARF resolution and to expose cached SDT events. Feature functions inform probe command generation about kernel tracefs syntax support.

## Risks
Tracefs writes are privileged and kernel-version-sensitive. Partial cache writes can corrupt probe cache state if rollback fails. `probe_cache_entry__get_event` returns the count parsed so far even if parsing breaks, so callers need to handle incomplete conversion carefully. Static caching in `scan_ftrace_readme` can miss feature changes after remounts or kernel updates. SDT operand parsing is architecture-sensitive and may silently skip invalid operands.

## Test/build signals
Signals include successful builds with and without libelf/GELF support, `perf probe --add/--del --cache`, cache list/purge behavior, SDT discovery on binaries with `.note.stapsdt`, and feature detection on kernels with different tracefs `README` contents. Permission and missing-config warnings are also important runtime checks.
