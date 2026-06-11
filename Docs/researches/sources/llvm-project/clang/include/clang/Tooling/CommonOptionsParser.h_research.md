# Research: sources/llvm-project/clang/include/clang/Tooling/CommonOptionsParser.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/CommonOptionsParser.h`
- Shared CLI parser for standalone Clang tools: parses common options, locates/loads a compilation database, captures source paths, and builds an `ArgumentsAdjuster` from `--extra-arg*`.
- `create()` returns `Expected<CommonOptionsParser>` instead of exiting; the wrapper also exposes `ArgumentsAdjustingCompilations`, which layers multiple adjusters on an underlying `CompilationDatabase`.
- Risk/study note: constructor/init may rewrite `argc`/`argv` to consume fixed-compilation flags; tools using it should treat argv as mutable input.
