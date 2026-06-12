# Research: sources/linux/scripts/stackdelta

## Purpose
`stackdelta` compares two stack-usage reports and prints functions whose reported stack use changed.

## Important APIs/Data Structures
The Perl function `read_stack_usage_file()` returns a hash keyed by `file<TAB>function`, with values containing `size` and `type`. It normalizes function names by dropping numeric-only GCC artifacts and stripping suffixes after `.`; it also strips line numbers from file paths.

## Control Flow
The script requires exactly two files, loads old and new reports, computes common keys, sorts them, and prints `file function old new delta` for nonzero size changes.

## Dependencies
It depends on Perl and the tabular format produced by `stackusage`.

## Integration Points
It is the comparison companion to `scripts/stackusage`, supporting before/after analysis of compiler or code changes.

## Risks
It ignores new and removed functions, and suffix stripping may merge distinct compiler-generated functions. It does not sort by delta magnitude unless the caller pipes to `sort`.

## Test/Build Signals
No output means no changed common function stack sizes. Each output line shows old size, new size, and signed delta.
