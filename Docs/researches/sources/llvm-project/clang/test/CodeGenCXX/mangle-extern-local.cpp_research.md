# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-extern-local.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-extern-local.cpp`
- Purpose: verifies mangling/linkage of `extern` declarations introduced inside functions, methods, local classes, namespaces, and `extern "C"` scopes.
- Important symbols/config: `f1`, namespace `N::f2`, `S::f3`, local class `LC::localfunc`, `f4`.
- Dependencies/integration: i386 unknown target; checks external globals/functions get correct mangled or unmangled names.
- Risks/study notes: concise name-lookup plus mangling test for block-local extern declarations.
