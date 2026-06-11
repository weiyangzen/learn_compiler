# Research: sources/llvm-project/clang/test/Analysis/ctu/unknown-parts-in-triples.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/unknown-parts-in-triples.cpp`
CTU triple-compatibility regression: imported AST was built for `x86_64-pc-linux-gnu`, analysis runs under `x86_64-unknown-linux-gnu`, and `-Werror=ctu` enforces that an unknown triple component must not spuriously reject otherwise matching targets.
