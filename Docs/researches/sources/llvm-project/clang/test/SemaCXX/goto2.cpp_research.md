# Research: sources/llvm-project/clang/test/SemaCXX/goto2.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/goto2.cpp`
Purpose: acceptance/regression test for a previously problematic nested `goto end;` pattern and `asm goto` inside `try`, `catch`, and discarded `if constexpr(false)` blocks. Symbols/config: `fun`, `subfun`, `asm_goto_try_catch`. Dependencies/integration: no-diagnostics file covering control-flow analysis and GNU asm goto parsing in C++17 with exceptions enabled. Risks/study: the key value is that nested scopes and EH regions should not mis-handle local labels.
