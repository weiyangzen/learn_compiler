# Research: sources/llvm-project/clang/test/SemaSYCL/special-class-attribute.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/special-class-attribute.cpp`
Purpose: semantic checks for `sycl_special_class`. Important symbols: classes/structs `class1`..`class12`, `struct1`..`struct7`; core rule is exactly one in-class defined `__init` method. Dependencies: `-fsycl-is-device -verify`. Integration role: locks appertainment to classes, no-arguments rule, forward-decl merge behavior, and strict `__init` definition requirements. Risks: diagnostic text is very policy-specific; any design change to this attribute will rewrite many cases. Study notes: nearly every case reduces to whether there is one and only one in-class `__init()` definition.
