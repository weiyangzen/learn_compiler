# Research: sources/linux/tools/perf/util/parse-sublevel-options.c

## Purpose
`parse-sublevel-options.c` parses comma-separated sub-options of the form `name` or `name=value` and writes integer values into caller-provided option descriptors.

## Important APIs/data structures
The public API is `perf_parse_sublevel_options(const char *str, struct sublevel_option *opts)`. Each `struct sublevel_option` entry, declared in the header, provides a name and an integer pointer to update. Internal `parse_one_sublevel_option` handles one token.

## Control flow
The top-level parser duplicates the input string, tokenizes it with `strtok` on commas, and processes each token. Single options default to value `1`; options with `=` parse the right side through `atoi`. Unknown option names and allocation failures return `-1`.

## Dependencies
It depends on stdlib/string/stdio, perf debug logging, and the sublevel option descriptor structure.

## Integration points
Perf command options that have nested sublevel settings can reuse this generic parser by passing a sentinel-terminated descriptor array.

## Risks
`atoi` provides no error reporting, so malformed values become zero silently. `strtok` is not reentrant, though this function uses it only locally. Duplicate options are accepted with last-write-wins behavior.

## Test/build signals
Tests should cover bare names, explicit values, unknown names, empty strings, duplicate settings, malformed numbers, and descriptor arrays terminated by `name == NULL`.
