# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-gh88906.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas-gh88906.cpp`
- Purpose: regression for distinct lambda mangling in class member initializers so overload sets/constructors do not collide.
- Important symbols/config: class `func` templated ctors, `GH88906()` with local class `Test` containing members `a`, `b`, `c` initialized from lambdas.
- Dependencies/integration: Linux Itanium, compat-18 comparison, and i386 MSABI.
- Risks/study notes: ABI regression test; older compat mode shows prior mangling shape for comparison.
