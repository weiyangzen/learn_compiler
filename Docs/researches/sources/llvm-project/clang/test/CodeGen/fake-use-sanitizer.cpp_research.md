# Research: sources/llvm-project/clang/test/CodeGen/fake-use-sanitizer.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-sanitizer.cpp`
Purpose: regression for interaction between fake uses and UBSan null checks, especially references declared after early returns. `foo()` with `va`/`vb` shows fake uses should only appear on reachable declaration paths, and sanitizer checks should not instrument fake-use arguments.
