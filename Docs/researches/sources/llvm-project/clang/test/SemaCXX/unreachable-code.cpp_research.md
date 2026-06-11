# Research: sources/llvm-project/clang/test/SemaCXX/unreachable-code.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unreachable-code.cpp`
- Purpose: regression suite for `-Wunreachable-code-aggressive`.
- Important symbols/config: dead `return`, dead `bar()` after `break`/`goto`/`continue`, block literals, `throw`, weak symbols, `[[likely]]`/`[[unlikely]]`, `[[clang::musttail]]`, and `if constexpr`.
- Dependencies/integration: CFG reachability plus special handling for exceptions, weak references, attributes, and compile-time branch pruning.
- Risks/study notes: warning aggressiveness is intentionally tested against many false-positive traps; `if constexpr` and `musttail` are especially parser/Sema-sensitive.
