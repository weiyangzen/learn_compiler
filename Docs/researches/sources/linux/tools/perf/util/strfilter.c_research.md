# Research: sources/linux/tools/perf/util/strfilter.c

## Purpose

`strfilter.c` parses and evaluates glob-based boolean string filters. Rules can combine glob expressions with `&`, `|`, `!`, and parentheses, then compare candidate strings against the resulting expression tree.

## Important APIs and Data Structures

Public APIs are `strfilter__new()`, `strfilter__or()`, `strfilter__and()`, `strfilter__compare()`, `strfilter__delete()`, and `strfilter__string()`. The expression tree uses `struct strfilter_node` with left and right branches and a `p` pointer containing either an operator token or a heap-allocated glob rule.

## Control Flow

Parsing tokenizes the rule string while respecting whitespace, operators, parentheses, escapes, and glob character-class `!`. `strfilter_node__new()` recursively builds an expression tree, giving `&` tighter local binding than root-level `|` through tree rewrites. Append APIs parse a new rule and wrap the old root and new rule in an OR or AND node. Evaluation recursively applies OR, AND, NOT, or `strglobmatch()`. String reconstruction walks the tree and adds parentheses where needed.

## Dependencies

The implementation depends on `string2.h` for glob matching, Linux ctype/string/zalloc helpers, errno, and stdlib allocation.

## Integration Points

Perf filtering code can use this generic filter for user-provided glob expressions over event names, symbols, or other strings. It shares glob semantics with `string.c`.

## Risks

The parser is recursive and can consume deep nesting. Parse errors and allocation failures are both signaled through a nullable error pointer, so callers must distinguish `*err == NULL` from syntax positions. Operator tokens are static strings while rules are heap strings, so deletion depends on `is_operator()`. Reconstructed strings are allocated and must be freed.

## Test and Build Signals

Signals include parsing simple globs, NOT, AND, OR, nested parentheses, escaped operators, character classes with `!`, append-by-AND/OR, syntax errors with reported positions, allocation-failure paths, and round-trip `strfilter__string()` output.
