# Research: sources/llvm-project/clang/test/AST/pragma-attribute-cxx-subject-match-rules.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/pragma-attribute-cxx-subject-match-rules.cpp`
Large pragma-attribute subject-matcher coverage test using `#pragma clang attribute push(..., apply_to = any(SUBJECT))` with many `-DSUBJECT=` configurations. It validates which declarations receive `AnnotateAttr` across namespaces, aliases, enums, records, fields, functions, variables, and predicate filters like `is_member`, `is_global`, `unless(is_union)`; risk is matcher routing or AST dump order drift, and the file doubles as a compact spec for subject rules.
