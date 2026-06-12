# Research: sources/linux/tools/perf/util/parse-sublevel-options.h

## Purpose
`parse-sublevel-options.h` declares the descriptor and parser for simple comma-separated nested option strings.

## Important APIs/data structures
`struct sublevel_option` maps an option name to an `int *value_ptr`. The array is sentinel-terminated with a null `name`. `perf_parse_sublevel_options` parses a string and updates matching pointers.

## Control flow
Callers define a descriptor array, pass it with the user string, and inspect the referenced integers after a successful parse.

## Dependencies
This header has no heavy dependencies beyond standard C declarations supplied by including code.

## Integration points
It supports command-specific option parsers that want a compact `a=1,b,c=3` syntax without writing new parsing logic.

## Risks
The parser mutates pointed-to integers directly and has no rollback on later token failure. Callers must ensure all `value_ptr` fields are valid.

## Test/build signals
Build validates descriptor layout. Runtime tests should cover successful direct updates and failure behavior when one token is unknown.
