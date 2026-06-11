# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonnullGlobalConstantsChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonnullGlobalConstantsChecker.cpp`
- Purpose: assumes certain constant global pointers are non-null to improve analysis precision for framework-style extern constants defined in other translation units.
- Important symbols: cached identifiers for `NSString`, `CFStringRef`, `CFBooleanRef`, `CFNullRef`; `isGlobalConstString()` inspects `VarRegion` globals, const qualification, typedef and attributed-type chains; `isNonnullType()` recognizes supported families.
- Dependencies/integration: `checkLocation()` triggers only on loads, fetches the loaded value, and adds a non-null constraint when the global matches the whitelist.
- Risks/study notes: this is intentionally opinionated and narrow. It only covers a few string/CF constant shapes (`char *const`, `NSString* const`, certain CF typedefs) and may miss equivalent custom APIs or non-load contexts.
