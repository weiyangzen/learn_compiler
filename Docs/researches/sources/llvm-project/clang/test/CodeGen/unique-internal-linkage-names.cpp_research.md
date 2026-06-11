# Research: sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.cpp`
Purpose: checks unique suffixing of internal-linkage C++ symbols, including anonymous namespaces, local statics, multiversioning, and local-class methods. Symbols `glob`, `foo`, `getM`, `mver` variants, anonymous `A`, and `test`; risk is missing or inconsistent uniquing on resolvers or target clones.
