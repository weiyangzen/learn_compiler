# Research: sources/linux/tools/perf/util/probe-finder.c

## Purpose
`probe-finder.c` converts user perf-probe expressions into concrete tracefs probe locations and arguments using DWARF debuginfo. It resolves functions, lines, lazy source patterns, inline instances, available variables, variable locations/types/fields, line ranges, reverse address-to-source lookup, and source-path recovery.

## Important APIs/data structures
Public functions are `is_known_C_lang`, `debuginfo__find_trace_events`, `debuginfo__find_probe_point`, `debuginfo__find_line_range`, `debuginfo__find_available_vars_at`, and `find_source_path`. Internally it uses `probe_finder` as the shared state carrier, with specialized wrappers `trace_event_finder`, `available_var_finder`, and `line_finder`. `probe_trace_arg_ref` chains model dereference and field offsets in tracefs syntax.

## Control flow
Trace-event discovery starts in `debuginfo__find_trace_events`, allocates a bounded result array, sets `add_probe_trace_event` as the callback, and calls `debuginfo__find_probes`. That function loads ELF machine metadata and CFI, then delegates to `debuginfo__find_probe_location`. Location lookup first tries `.debug_pubnames` for non-glob functions, then walks compilation units. Depending on the probe point, it searches by function, absolute line, or lazy line pattern. Function probes may skip unoptimized uprobe prologues, resolve inline instances unless disabled, and call the callback for each matching scope.

When a point is found, `call_probe_finder` establishes the real subprogram DIE and frame-base ops, including CFA expansion through `.eh_frame` or `.debug_frame`. `add_probe_trace_event` converts the address to a trace point, expands `$vars` or `$params`, then resolves each argument with `find_variable`. Variable conversion maps DWARF locations to registers, frame-base offsets, constants, or static `@var` references; field conversion walks arrays, pointers, structs, unions, and unnamed members; type conversion emits tracefs scalar, string, user-string, or bitfield suffixes.

Available-variable lookup reuses the same probe search path but collects valid locals and optional external variables. Line-range lookup walks functions or CUs and records reversible source lines. Reverse lookup from address relocates by text offset, finds CU/function/inline context, and returns a relative line or offset.

## Dependencies
The file depends heavily on libdw and perf DWARF helpers from `dwarf-aux.h` and `debuginfo.h`, ELF metadata, call frame information, `intlist`, `strbuf`, `strlist`, build-id/source helpers, tracefs feature detection from `probe-file.c`, and global probe/symbol configuration.

## Integration points
This module feeds `probe-file.c` with resolved `probe_trace_event` arrays. It is the implementation behind `perf probe --add`, `--vars`, `--line`, and address-to-source reporting when debuginfo is available. `find_source_path` integrates source-prefix settings and debuginfod retrieval for lazy line matching.

## Risks
DWARF data can be incomplete, optimized out, or inconsistent with source files. Inline and shared-address lines can produce multiple or ambiguous probe points. Variable location support is limited to specific DWARF ops and may fail on complex expressions. The magic immediate placeholder path depends on tracefs immediate-value support. The code is memory-allocation and ownership intensive; failed partial event construction must clear nested fields.

## Test/build signals
Strong signals include libdw-enabled perf builds, `perf probe` tests on optimized and unoptimized binaries, inline function probes, lazy line matches, `$vars`/`$params` expansion, bitfield/string/user access arguments, unavailable variable diagnostics, line-range output, source-prefix/debuginfod behavior, and reverse address lookup.
