# Research: sources/llvm-project/clang/include/clang/Basic/OperatorKinds.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OperatorKinds.h`
- Public enum/API wrapper around `OperatorKinds.def`.
- Important symbols:
  - `enum OverloadedOperatorKind` with `OO_None`, `OO_*`, `NUM_OVERLOADED_OPERATORS`.
  - `getOperatorSpelling`.
  - `getRewrittenOverloadedOperator` for rewrite relations such as `<`/`<=`/`>`/`>=` to `<=>`, and `!=` to `==`.
  - `isCompoundAssignmentOperator`.
- Dependencies/configuration:
  - Enum values come directly from `OperatorKinds.def`.
- Integration role:
  - Shared representation for parser, sema, and overload resolution.
- Risks:
  - `isCompoundAssignmentOperator` depends on contiguous enum ordering from `OO_PlusEqual` to `OO_PipeEqual`.
- Study notes:
  - The rewrite helper is a concise hint at C++20 comparison rewriting support.
