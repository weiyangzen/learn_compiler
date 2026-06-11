# Research: sources/llvm-project/clang/include/clang/Tooling/ArgumentsAdjusters.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/ArgumentsAdjusters.h`
- Defines `ArgumentsAdjuster`, a functional transformation over compile command argv plus filename, and factory helpers for common mutations.
- Important adjusters: syntax-only, strip output, strip dependency-file flags, insert extra args at begin/end, strip plugins, and sequential composition via `combineAdjusters`.
- Integration role: shared pre-execution normalization layer for tooling executors and `CommonOptionsParser`.
