# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/Namespaces.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Namespaces.h`
- Purpose: namespace-heavy C++ fixture for APINotes matching inside nested and inline namespaces.
- Important symbols: multiple `Namespace1::*` decls, nested `char_box` structs, methods, nested namespaces named `Namespace1`, typedef/using declarations, `InlineNamespace1`.
- Dependencies/integration: consumed by `namespaces.cpp`.
- Risks/study notes: repeated names in different namespace paths intentionally stress fully-qualified matching.
