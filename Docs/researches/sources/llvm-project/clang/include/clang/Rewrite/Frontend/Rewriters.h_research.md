# Research: sources/llvm-project/clang/include/clang/Rewrite/Frontend/Rewriters.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/Rewriters.h`
- Purpose: simple declarations for concrete preprocessor-driven rewrite entry points.
- Important symbols: `RewriteMacrosInInput`, `DoRewriteTest`, `RewriteIncludesInInput`.
- Dependencies/integration/risk: driven by `Preprocessor` and `PreprocessorOutputOptions`; thin public surface, with most semantics pushed into implementations.
