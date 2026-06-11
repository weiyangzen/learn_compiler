# Research: sources/llvm-project/clang/test/CodeGen/inline-stacksize.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-stacksize.c`
Purpose: tests that `-finline-max-stacksize=64` becomes a function attribute in emitted IR. Only `foo` matters, and the attribute check distinguishes default vs explicit flag. Dependency is `-O2` plus IR attribute emission. Integration role: protects option plumbing from driver/frontend into IR metadata/attributes consumed later by inliner heuristics. Risk is mostly configuration loss.
