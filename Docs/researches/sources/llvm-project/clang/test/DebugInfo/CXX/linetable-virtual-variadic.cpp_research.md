# Research: sources/llvm-project/clang/test/DebugInfo/CXX/linetable-virtual-variadic.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-virtual-variadic.cpp`
Regression test for variadic virtual function debug info on a target (`sparc64`) that avoids `musttail`, covering both the real override and the compiler-generated thunk. It integrates ABI lowering with line-table-only/directives-only debug emission, and the main risk is missing or malformed `DISubprogram`/`DILocation` on thunks for variadic virtual dispatch.
