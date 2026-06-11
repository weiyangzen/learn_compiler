# Research: sources/llvm-project/clang/test/FixIt/format-darwin-enum-class.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/format-darwin-enum-class.cpp`
Purpose: format-warning fix-its for Darwin typedef-backed `enum class` values passed to `printf`. Symbols/config: `CFIndex`, `NSInteger`, `NSUInteger`, LP64-dependent typedefs. Deps/integration: format checker plus cast insertion and format-specifier rewrite. Risks/study: target ABI changes the correct cast/format width.
