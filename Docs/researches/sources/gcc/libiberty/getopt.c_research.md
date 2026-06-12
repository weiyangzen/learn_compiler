# Research: sources/gcc/libiberty/getopt.c

## Purpose
Implements the core GNU `getopt` state machine, including short-option parsing, argument handling, ordering modes, and long-option support via `_getopt_internal`.

## Important APIs/Data Structures
Exports the global parser state `optarg`, `optind`, `opterr`, and `optopt`, plus `_getopt_internal` and `getopt`. Internal state includes `nextchar`, non-option range markers, and the `ordering` enum controlling `REQUIRE_ORDER`, `PERMUTE`, or `RETURN_IN_ORDER`.

## Control Flow
Initialization derives ordering from `optstring` and `POSIXLY_CORRECT`. Each call advances through `argv`, optionally permutes non-options with `exchange`, handles `--`, detects long-option syntax when asked, then parses short option clusters and consumes required or optional arguments.

## Dependencies
Depends on `getopt.h`, stdio/string/stdlib support, configuration macros, and some glibc-specific compatibility guards. It is designed to work both inside and outside glibc-style environments.

## Integration Points
This is the shared engine used directly by `getopt` and indirectly by `getopt_long`/`getopt_long_only` in `getopt1.c`. Any command-line tool in the tree can rely on this behavior instead of host libc parsing.

## Risks
The parser is global-state based and not reentrant. It may permute `argv`, which surprises callers that assume the array remains untouched, and its many compatibility paths make semantic drift easy if modified casually.

## Test/Build Signals
The file includes a `TEST` main for standalone exercising. Good validation needs behavioral tests for ordering modes, missing arguments, ambiguous long options, and interaction with repeated calls.
