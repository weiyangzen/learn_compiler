# Research: sources/llvm-project/clang/test/SemaCXX/nested-name-spec-locations.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nested-name-spec-locations.cpp`
- `Purpose / integration`: Diagnostic-location regression for nested-name-specifier errors in stretched-out, multi-line dependent syntax.
- `Key points`: Templates force invalid “pointer to reference” forms deep inside `typename`, dependent pseudo-destructors, dependent template specializations, and template-template arguments; notes verify the right instantiation chains. The main value is source-range precision, not rule novelty.
