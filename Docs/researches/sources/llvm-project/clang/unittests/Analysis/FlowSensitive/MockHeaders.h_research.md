# Research: sources/llvm-project/clang/unittests/Analysis/FlowSensitive/MockHeaders.h

Source group: `group-006112-fc3ffcf1a279`
Grouped report: `Docs/researches/groups/group-006112-fc3ffcf1a279_research.md`

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/MockHeaders.h`
- Purpose: declares the mock-header provider used by dataflow tests.
- Important symbols: `std::vector<std::pair<std::string, std::string>> getMockHeaders();`.
- Integration role: narrow API surface for injecting virtual headers into AST builds.
- Risks/study notes: interface is intentionally minimal; all semantics live in `MockHeaders.cpp`.
