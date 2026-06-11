# Research: sources/llvm-project/clang/test/Modules/using-directive.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-directive.cpp`
- Purpose: validates how namespace `using` directives propagate visibility through imported modules and submodules.
- Important symbols/configuration: module `a.b` defines `b::n`, `a.c` imports `a.b` and does `namespace c { using namespace b; }`, and top-level module `a` imports `a.c` then does `using namespace c;`; `use1`, `use2`, and `use3` probe progressively broader imports.
- Dependencies/integration: uses inline `#pragma clang module` definitions and `-fmodules-local-submodule-visibility`.
- Risks/study notes: shows that importing a submodule does not retroactively inject names into unrelated scopes; only the parent module’s using-directive exposes `n` unqualified at global scope.
