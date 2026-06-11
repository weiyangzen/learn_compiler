# Research: sources/llvm-project/clang/lib/Tooling/CommonOptionsParser.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/CommonOptionsParser.cpp`
Purpose: parses common CLI options for standalone Clang tools and wraps the compilation database with argument adjusters. Important symbols: `CommonOptionsParser::HelpMessage`, `ArgumentsAdjustingCompilations`, `CommonOptionsParser::init`, `create`, and constructor overload; local options include `-p`, positional source paths, `-extra-arg`, and `-extra-arg-before`. Dependencies/integration: uses LLVM command-line parsing, `FixedCompilationDatabase::loadFromCommandLine`, compilation DB autodetection, and tooling adjusters. Risks/study notes: statically-declared `cl::opt`/`cl::list` objects are reset and hidden per invocation, so this code assumes the usual LLVM `cl` global-option model. When no DB is found it falls back to an empty `FixedCompilationDatabase` and emits a warning to stderr.
