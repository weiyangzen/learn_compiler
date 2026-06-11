# Research: sources/llvm-project/clang/test/OpenMP/num_teams_clause_ast.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/num_teams_clause_ast.cpp`
- Purpose: AST-print test for `num_teams(lower:upper)` syntax across `teams`, `target teams`, and distribute variants.
- Important symbols/config: exercises literals, variables, array subscripts, nested parenthesized expressions, and templates in `test_template_type`. `CHECK` lines ensure printer preserves delimiter matching and expression text.
- Dependencies/integration/risk: parser/printer-focused, not codegen-focused. Valuable for new two-bound syntax because nested `:` parsing is delimiter-sensitive.
