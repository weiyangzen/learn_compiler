# Research: sources/linux/tools/testing/selftests/bpf/json_writer.c

## Purpose
Implements a small streaming JSON writer with automatic comma handling and optional pretty printing.

## Important APIs/data structures
`struct json_writer` tracks output `FILE`, nesting depth, pretty flag, and separator state. Public functions create/destroy writers, toggle pretty mode, reset state, write names and scalar values, write field pairs, and start/end objects or arrays.

## Control flow
Begin/end functions update depth and separator state. Value functions emit separators before data. Pretty mode inserts newlines and indentation. String output escapes common C control characters, quotes, and backslashes.

## Dependencies
Uses stdio, stdarg, assert, malloc, inttypes, and `json_writer.h`.

## Integration points
Shared utility for selftests or tools that need JSON output without pulling in a full JSON library.

## Risks
String escaping does not emit Unicode escapes for arbitrary control characters. `jsonw_destroy` asserts depth is zero, so callers must balance arrays/objects.

## Test/build signals
Valid JSON output with correct comma placement and no depth assertion failures.
