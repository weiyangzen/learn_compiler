# Research: sources/llvm-project/llvm/lib/Analysis/FloatingPointPredicateUtils.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/FloatingPointPredicateUtils.cpp`
- Purpose: function-specific specializations for floating-point predicate utility hooks.
- Key symbols:
  - `queryDenormalMode(const Function&, Value*)`
  - `lookThroughFAbs(const Function&, Value*, Value*&)`
  - `matchConstantFloat(const Function&, Value*)`
- Dependencies/integration:
  - Uses `PatternMatch` helpers and function-level denormal-mode queries.
  - Specialized template methods likely back a generic predicate simplification framework.
- Important behavior:
  - Denormal mode is selected from the scalar floating semantics of the queried value type.
  - Constant matching accepts poison via `m_APFloatAllowPoison`.
  - `lookThroughFAbs` peels one `fabs` layer.
- Risks/study notes:
  - Extremely narrow file: only template specializations, no broader control flow.
  - Semantics are function-sensitive, not module/global-sensitive.
