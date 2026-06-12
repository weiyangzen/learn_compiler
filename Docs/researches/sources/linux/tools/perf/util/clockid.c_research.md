# Research: sources/linux/tools/perf/util/clockid.c

## Purpose
Parses perf clockid option values and records selected clock ids and resolutions in recording options.

## Important APIs/data structures
Exports `parse_clockid` and `clockid_name`. Internal `struct clockid_map` maps user names and aliases to `clockid_t` values. Compatibility macros define clock ids missing on older distros.

## Control flow
`parse_clockid` handles unset, duplicate selection, numeric ids, optional `CLOCK_` prefixes, and named aliases. Successful parsing sets `record_opts.use_clockid`, `clockid`, and `clockid_res_ns` using `clock_getres`. Unknown values warn and clear `use_clockid`.

## Dependencies
Depends on parse-options, time APIs, Linux time constants, perf debug/UI warning, and `record_opts`.

## Integration points
Used by perf record option parsing to choose timestamp source for event samples.

## Risks
Numeric values are accepted without validating semantic suitability beyond `clock_getres`. Resolution failures warn but do not fail parsing. Duplicate settings return `-1`.

## Test/build signals
Test numeric ids, aliases, `CLOCK_` prefix, unset handling, duplicate settings, unknown names, and build hosts missing newer clock macros.
