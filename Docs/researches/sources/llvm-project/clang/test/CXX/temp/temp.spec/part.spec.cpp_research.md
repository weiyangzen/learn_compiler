# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/part.spec.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/part.spec.cpp`
Large access-control matrix for partial and full specializations, especially the rule that access checks are relaxed for template arguments in specialization heads but not in bodies/bases/member specs that still require access. `TestClass` provides public/protected/private types, aliases, functions, and constants; the `IT*`, `CT*`, `PCT*`, `CTT*`, and `PCTT*` template families probe explicit instantiations, full specializations, partial specializations, nested templates, dependent-template specialization limits, and access failures in base clauses.
