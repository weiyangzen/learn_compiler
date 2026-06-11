# Research: sources/llvm-project/clang/test/Sema/attr-decl-after-definition.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-decl-after-definition.c`
Purpose: older GNU-attribute variant of “attribute after definition” behavior for functions, variables, and structs. Important cases are `foo`, `bar`, and `zed*`, showing matching late attributes can merge while new visibility/constructor/packed information must precede the defining declaration. Integration role: regression coverage for redeclaration merging and conflict diagnostics. Risk/study note: visibility mismatches are errors, whereas merely-late extra attributes are warnings.
