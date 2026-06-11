# Research: sources/llvm-project/clang/test/Index/crash-preamble-classes.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/crash-preamble-classes.cpp`
Purpose: crash regression for repeated reparsing with an included header that supplies class context (`crash-preamble-classes.h`). Integration: editing mode with `-test-load-source-reparse 5 local` is the key path, so the file mainly protects preamble/class deserialization stability.
