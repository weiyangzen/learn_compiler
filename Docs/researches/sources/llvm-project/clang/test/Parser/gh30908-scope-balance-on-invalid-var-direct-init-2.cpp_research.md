# Research: sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-2.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-2.cpp`
- Purpose: related scope-balance regression in the presence of a missing include and invalid static member initialization.
- Key details: despite `<non-exist-header>`, later class/template declarations and `E<Z> Z::e(&__UNKNOWN_ID__);` must parse far enough for the intended diagnostics.
- Integration/risk/study notes: guards against parser desynchronization after preprocessor failure plus bad initializer.
