# Research: sources/llvm-project/clang/test/SemaCXX/alias-template.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/alias-template.cpp`
Purpose: exhaustive semantic test for alias templates: redeclaration, illegal type-id syntax, shadowing, tag definitions, SFINAE, access control, recursion, and template-specific parsing failures. Important symbols are the many focused namespaces (`IllegalTypeIds`, `ShadowTemplateParam`, `SFINAE`, `PR39623`, etc.) rather than any shared runtime entity. Integration role is template alias parsing and substitution diagnostics; risk is recovery logic masking wrong primary errors, which this file explicitly guards against.
