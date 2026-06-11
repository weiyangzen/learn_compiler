# Research: sources/llvm-project/clang/test/SemaCXX/namespace.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/namespace.cpp`
- `Purpose / integration`: Baseline namespace semantics test: conflicts with other symbol kinds, reopening namespaces, lookup through nested namespaces, anonymous-namespace variables, and typo handling.
- `Key points`: Rejects using namespace names as expressions/types, redefinitions of `A`/`B`/`C` as different kinds, and tests namespace-scope variable lookup across reopenings; `PR6620` includes anonymous-namespace object/function call interaction. This is fundamental namespace rule coverage.
