# Research: sources/llvm-project/clang/test/Driver/darwin-framework-search-paths.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-framework-search-paths.c`
- Purpose: validates default framework search path injection on Darwin and suppression under `-nostdinc` / `-nostdlibinc`.
- Important config: SDK-rooted `System/Library/Frameworks`, `System/Library/SubFrameworks`, `Library/Frameworks`.
- Integration role: Darwin header/framework search policy test.
- Risk/study note: framework search behavior is distinct from the embedded MachO tests, which explicitly expect none.
