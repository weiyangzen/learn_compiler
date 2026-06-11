# Research: sources/llvm-project/clang/test/CodeGen/designated-initializers.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/designated-initializers.c`
Purpose: large regression suite for C designated initializers across unions, anonymous members, overwritten string initializers, nested aggregates, flexible-ish anonymous layouts, and side-by-side union member overwrites. Symbols include many globals (`u`, `ds*`, `overwrite_string*`, `union_16644_instance_*`, `D`, `lab`) plus `test1/test2`; major risks are layout selection, last-writer-wins semantics, and anonymous-field path resolution.
