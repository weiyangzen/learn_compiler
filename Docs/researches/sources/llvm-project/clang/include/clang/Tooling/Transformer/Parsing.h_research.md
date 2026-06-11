# Research: sources/llvm-project/clang/include/clang/Tooling/Transformer/Parsing.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Transformer/Parsing.h`
- Purpose: declares parser support for textual Transformer DSL fragments, currently only `RangeSelector`.
- Important symbols: `parseRangeSelector(StringRef Input)`.
- Dependencies: `RangeSelector.h`, matcher types, LLVM error handling.
- Integration role: enables string-based construction of selector logic, likely for tests, configs, or interactive tooling.
- Risks/study notes: grammar is intentionally restricted; no escapes for node IDs and no `charRange` syntax, so it is not a complete textual mirror of the C++ API.
