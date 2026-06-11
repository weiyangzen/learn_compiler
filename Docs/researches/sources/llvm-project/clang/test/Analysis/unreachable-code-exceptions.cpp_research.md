# Research: sources/llvm-project/clang/test/Analysis/unreachable-code-exceptions.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unreachable-code-exceptions.cpp`
- `Purpose:` Ensures the unreachable-code checker respects exception constructs.
- `Key symbols/config:` `try`/`catch` in `fp_90162()` should produce no diagnostics.
- `Dependencies/integration:` Requires `-fcxx-exceptions -fexceptions` and `alpha.deadcode.UnreachableCode`.
- `Risks/study notes:` The key rule is that catch handlers are assumed reachable.
