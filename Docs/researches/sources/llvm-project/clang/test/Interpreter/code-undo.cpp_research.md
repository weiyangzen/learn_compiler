# Research: sources/llvm-project/clang/test/Interpreter/code-undo.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/code-undo.cpp`
Purpose: tests `%undo` against variable definitions, function redefinitions, and inline function visibility. Important symbols: `x1`, `x2`, `foo`, `bar`, and several `printf` probes. Integration: ensures incremental state rollback removes previous declarations/definitions cleanly. Risks/study: undone inline function use after `%undo` is a particularly stateful edge.
