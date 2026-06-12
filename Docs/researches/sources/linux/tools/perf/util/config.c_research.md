# Research: sources/linux/tools/perf/util/config.c

## Purpose
Implements perf configuration parsing, config-set storage, default config dispatch, build-id directory setup, and helper conversion routines.

## Important APIs/data structures
Exports `stat_config`, `buildid_dir`, config parsers/converters, `perf_default_config`, `perf_config`, config-set allocation/loading/deletion, `perf_config_scan`, and `perf_config_get`. `struct perf_config_set` owns lists of sections and items declared in `config.h`.

## Control flow
The parser reads Git-style config files, handling sections, quoted subsection names, comments, escapes, and booleans. Config is collected from an exclusive file or system/user files into a cached `config_set`. `perf_config` iterates collected key/value pairs through a callback. Default dispatch routes prefixes to core, hist, UI, call-graph, buildid, stat, and addr2line handlers.

## Dependencies
Depends on perf cache/path helpers, callchain, header, event/hist/stat/evsel config consumers, srcline, build-id, debug logging, Linux list/string/zalloc/ctype, and system file/stat APIs.

## Integration points
Central for `perf config` behavior and startup configuration of call graphs, hist display, stat formatting, build-id cache, proc-map timeout, and addr2line.

## Risks
Parser state is stored in file-scope globals, so parsing is not reentrant. `perf_config_set__init` initializes `ret` to `-1` and does not set success explicitly, although callers currently ignore it. Duplicated lines in the source suggest merge artifacts around `isspace` and buildid dispatch. Config values are strings until callback conversion.

## Test/build signals
Test system/global/exclusive config loading, malformed config diagnostics, escaped/quoted values, unit suffix parsing, boolean forms, ownership checks for `$HOME/.perfconfig`, and callback error propagation.
