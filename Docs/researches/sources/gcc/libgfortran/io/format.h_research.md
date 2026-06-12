# Research: sources/gcc/libgfortran/io/format.h

## Purpose
Defines the parsed-format data structures and parser/traversal API used by libgfortran formatted I/O.

## Important APIs and Data Structures
- `struct fnode`: one parsed format descriptor node, including descriptor kind, repeat count, descriptor-specific payload union, and traversal state.
- `fnode_array`: arena chunk holding 64 nodes.
- `format_data`: owns the copied format string, parser state, traversal state, and node arena list.
- Function declarations for parsing, traversal, error reporting, cache initialization/cleanup, and format-string memory management.

## Control Flow
The header is declarative, but the structure layout reveals the parser model: a tree of linked `fnode` objects rooted in a parenthesis node, with per-node counters and `current` pointers used during traversal and reversion.

## Dependencies
- `io.h` for token definitions, descriptor types, and `st_parameter_dt`.

## Integration Points
Included by formatted-I/O code and async code that needs parsed-format access. The `u.udf.vlist` member also shows direct support for user-defined format descriptors (`DT`) within the runtime parser ABI.

## Risks
- `fnode` layout is tightly coupled to `format.c`; changes ripple through parser, traversal, and any code inspecting node contents.
- The union packs many descriptor-specific fields, so misuse of `format` tags can misinterpret memory silently.

## Test/Build Signals
Signals are mostly structural: parser and traversal code must agree on every field’s meaning, and cache reset logic depends on `count` and `current` members being present and initialized exactly as `format.c` expects.
