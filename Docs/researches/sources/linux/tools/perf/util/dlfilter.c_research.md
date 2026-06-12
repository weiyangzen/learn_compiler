# Research: sources/linux/tools/perf/util/dlfilter.c

## Purpose
This file implements perf script's `--dlfilter` shared-object bridge. It loads user-provided filter libraries, exposes a stable callback table to them, converts perf internal samples/address locations into `perf_dlfilter_*` ABI structs, and dispatches event filtering callbacks.

## Important APIs/data structures
- `dlfilter__new()` locates and opens a filter shared object.
- `dlfilter__start()` and internal `dlfilter__stop()` invoke optional lifecycle hooks.
- `dlfilter__do_filter_event()` builds `perf_dlfilter_sample` and dispatches `filter_event` or `filter_event_early`.
- `perf_dlfilter_fns` supplies callbacks for resolving IPs, resolving data addresses, retrieving arguments, resolving arbitrary addresses, cleaning address-location private data, reading instruction bytes, retrieving source lines, reading event attributes, and reading object code.
- `get_filter_desc()` and `list_available_dlfilters()` support discovery and description display.

## Control flow
`dlfilter__new()` initializes path/argv state, then uses `dlopen()` and `dlsym()` to find lifecycle and filtering symbols. On start, the filter may initialize private data. For each sample, `dlfilter__do_filter_event()` stores the current perf context in `struct dlfilter`, copies scalar sample fields into an ABI sample struct, sets lazy address-location placeholders, marks the context valid, invokes the selected filter callback, and then invalidates the context. ABI helper callbacks check `ctx_valid` before resolving expensive data such as maps, symbols, source lines, instruction bytes, or object code.

## Dependencies
The file depends on dynamic loading (`dlfcn.h`), perf sample/event/evsel/map/thread/symbol/srcline helpers, `dso__data_read_offset()` for object-code reads, and `../include/perf/perf_dlfilter.h` for the shared ABI. It uses `get_argv_exec_path()` to find installed filters and build-time assertions to keep perf IP flags aligned with dlfilter flags.

## Integration points
This is the boundary between perf internals and external filter plugins. It integrates with event processing through the inline wrappers in `dlfilter.h`, with symbol resolution through `machine__resolve()` and `thread__find_symbol_fb()`, with instruction fetching through `perf_sample__fetch_insn()`, and with source lookup through `get_srcline_split()`. Discovery integrates with command-line option handling by listing filters from the current directory and the executable's `dlfilters` directory.

## Risks
The context fields in `struct dlfilter` are valid only during lifecycle or event callback windows, so callbacks outside those windows must fail. ABI compatibility depends on size fields and careful partial copies; newer `perf_dlfilter_al` fields require `has_priv()` checks. Filter libraries are arbitrary shared objects loaded into the perf process, so crashes or ABI mismatches affect perf directly. Snapshot-level source inspection shows duplicated-looking assignments/conditions, making build and warning checks especially important.

## Test/build signals
Build coverage requires libdl and the public dlfilter ABI header. Useful tests include loading by absolute path, current-directory relative path, installed dlfilters path, missing filter symbols, start/stop ordering, early and normal filtering, lazy IP/address resolution, instruction and object-code reads, source-line lookup, v0 ABI address cleanup without `priv`, and list/description behavior for valid and invalid `.so` files.
