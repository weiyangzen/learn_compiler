# Research: sources/llvm-project/clang/test/SemaCXX/gnu-asm-constexpr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/gnu-asm-constexpr.cpp`
Purpose: extensive test of C++26 GNU asm operands supplied as constant-expression string-like objects with `data()`/`size()`, including constexpr heap management, leaks, dependent types, packs, and invalid constraints/register names. Symbols/config: `RAIIBase`, `RAII`, `RAIILeak`, `string_view`, invalid message types, `test_leaks`, `test_packs`, `test_dependent1/2`. Dependencies/integration: covers both constant-evaluation rules and asm-specific operand validation under the GNU target. Risks/study: the leak-based failures show that “string object” validation is tied to constant-evaluation lifetime rules, not just structural shape.
