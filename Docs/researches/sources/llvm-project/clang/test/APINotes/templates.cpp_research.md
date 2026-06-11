# Research: sources/llvm-project/clang/test/APINotes/templates.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/templates.cpp`
- Purpose: verifies APINotes on templates and template specializations, including de-duplication.
- Important symbols/config: AST dumps for `Box` and `MoveOnly`; `CHECK` expects `import_owned` and `~Copyable` exactly once on primary template and on concrete specializations.
- Dependencies/integration: includes `Templates.h`.
- Risks/study notes: valuable for studying how notes propagate from primary templates to instantiated/specialized entities.
