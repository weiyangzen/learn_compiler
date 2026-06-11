# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Lookup.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Lookup.h`
- Declares a helper for namespace-qualification rewriting during refactoring.
- `replaceNestedName` emulates enough lookup to replace one nested-name specifier with another while minimizing added qualification; it explicitly does not do full C++ lookup or ADL.
- Risk note: since lookup is partial by design, callers should treat it as a textual/semantic heuristic, not a complete name-resolution engine.
