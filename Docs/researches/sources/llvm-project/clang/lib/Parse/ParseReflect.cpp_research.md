# Research: sources/llvm-project/clang/lib/Parse/ParseReflect.cpp

Source group: `group-004956-ae9794cb4149`
Grouped report: `Docs/researches/groups/group-004956-ae9794cb4149_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseReflect.cpp`
- Purpose: very early C++26 reflection parsing for `^^` expressions.
- Important symbols/configuration:
  - `Parser::ParseCXXReflectExpression()` is the only visible entry point.
  - It forces an unevaluated context with `EnterExpressionEvaluationContext`, consumes `tok::caretcaret`, and currently only accepts a restricted reflection operand path through `isCXXTypeId(TentativeCXXTypeIdContext::AsReflectionOperand)`.
  - Parsed type flow: `ParseTypeName` -> `Actions.GetTypeFromParser` -> synthesize `TypeSourceInfo` if needed -> canonicalize/unqualify type -> allow only builtin types -> `Actions.ActOnCXXReflectExpr`.
  - Visible TODOs explicitly note missing support for global namespace, reflection-name, id-expression, and broader `type-id` forms.
- Dependencies:
  - Depends on `Parser`, `Sema`, `TypeResult`, `TypeSourceInfo`, and diagnostics.
  - Includes `LocInfoType.h`, though the visible code path is mainly parser/sema driven.
- Integration role:
  - This is an expression parser leaf that converts the new token form into an AST/Sema action.
  - The function is intentionally conservative: it parses syntax but blocks almost all operand categories except builtin types.
- Risks:
  - Feature is clearly incomplete; callers must expect many valid future reflection operands to diagnose today.
  - Canonicalization/unqualification before the builtin check narrows behavior and may hide distinctions needed once richer reflection support lands.
  - Because it always enters an unevaluated context, semantic interactions with future operand forms will need careful expansion.
- Study notes:
  - Treat this as scaffolding rather than full feature logic.
  - The key current contract is “`^^` + builtin type-id only”; everything else ends at `diag::err_cannot_reflect_operand`.
  - Follow `ActOnCXXReflectExpr` and the parser entry point that dispatches to this function to see the complete path.
