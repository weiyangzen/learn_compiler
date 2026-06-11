# Research: sources/llvm-project/clang/test/DebugInfo/CXX/standalone-debug-attribute.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/standalone-debug-attribute.cpp`
Checks `__attribute__((standalone_debug))` overrides constructor-mode pruning and forces full type definitions for structs, unions, extern templates, required-complete types, and redeclarations. This is a targeted escape-hatch test for no-standalone-debug optimization heuristics.
