# Research: sources/llvm-project/clang/test/Coverage/ast-print-temp-class.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/ast-print-temp-class.cpp`
- Purpose: AST-print round-trip coverage for class templates, specializations, default arguments, partial specializations, and declaration-only templates.
- Important symbols/config: `C0`..`C30`, template-template params, `FIXME` comments mark unsupported printer cases.
- Dependencies/integration/risk: Good study file for template syntax breadth. Risks are printer omissions and unstable formatting around specialization syntax.
