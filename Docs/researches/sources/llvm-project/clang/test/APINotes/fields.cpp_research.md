# Research: sources/llvm-project/clang/test/APINotes/fields.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/fields.cpp`
- Purpose: checks APINotes application to fields, including nested-field lookup.
- Important symbols/config: AST dumps for `IntWrapper::value` and `Outer::Inner::value`; `CHECK` expects type rewrite to `ValueType` plus `UnavailableAttr` messages, and absence of spurious effects.
- Dependencies/integration: includes `Fields.h`.
- Risks/study notes: good signal that APINotes can rewrite field types as well as attach attrs.
