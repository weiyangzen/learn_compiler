# Research: sources/llvm-project/clang/include/clang-c/Documentation.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/Documentation.h`
Large supplemental C API for parsed documentation comments and symbol graph extraction. It defines `CXComment`, rich enums for comment node kinds/rendering/pass directions, tree-navigation/query functions, HTML/XML renderers, and newer `CXAPISet`/symbol graph APIs (`clang_createAPISet`, `clang_getSymbolGraphForUSR`, `clang_getSymbolGraphForCursor`). Integration role is tooling/doc-generation support on top of core libclang; risk is higher churn potential, which the header itself signals by describing this area as distinct from the core API.
