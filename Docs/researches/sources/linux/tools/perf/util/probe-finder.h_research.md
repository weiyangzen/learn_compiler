# Research: sources/linux/tools/perf/util/probe-finder.h

## Purpose
`probe-finder.h` declares the DWARF-backed probe resolution interface and the shared state structures used by `probe-finder.c`. It defines limits, special argument tokens, and the finder objects that convert perf probe requests into trace probe events or variable/line reports.

## Important APIs/data structures
Constants include `MAX_PROBE_BUFFER`, `MAX_PROBES`, `MAX_PROBE_ARGS`, `PROBE_ARG_VARS`, and `PROBE_ARG_PARAMS`. `is_c_varname` is a lightweight first-character check used to decide whether an argument should be treated as a C variable or copied raw. Under `HAVE_LIBDW_SUPPORT`, exported APIs include trace event finding, reverse probe point finding, line range finding, available variable finding, and `find_source_path`.

`struct probe_finder` carries the target `perf_probe_event`, debuginfo handle, callback, CU/function/scope state, current address/line/file, lazy line cache, frame-base and CFI data, ELF machine metadata, current argument conversion pointers, and skip-empty behavior. `trace_event_finder`, `available_var_finder`, and `line_finder` extend that state for specific result types.

## Control flow
Consumers initialize one of the specialized finder structures, set the embedded `probe_finder.callback`, and let `probe-finder.c` walk CUs, functions, lines, and scopes. The callback is invoked when a concrete probe point is discovered. For non-libdw builds, the header collapses `is_known_C_lang` to false and does not expose the DWARF APIs.

## Dependencies
The header depends on `intlist`, `build-id`, `probe-event`, Linux ctype helpers, and, when enabled, libdw-facing perf headers `dwarf-aux.h` and `debuginfo.h`.

## Integration points
It is included by probe command code that needs debuginfo resolution and by `probe-finder.c` itself. The structures directly reference `perf_probe_event`, `probe_trace_event`, `variable_list`, and `line_range`, tying the DWARF resolver to the common probe event model.

## Risks
The finder structs expose many implementation details, so changes to DWARF traversal or argument conversion can affect external users that allocate or inspect them. `is_c_varname` is deliberately incomplete and only checks the first character, so callers must not treat it as a full C identifier validator.

## Test/build signals
Builds should verify both `HAVE_LIBDW_SUPPORT` and no-libdw configurations. Runtime signals are successful use of `debuginfo__find_trace_events`, available variable listing, line range lookup, and reverse address lookup on binaries with representative C DWARF.
