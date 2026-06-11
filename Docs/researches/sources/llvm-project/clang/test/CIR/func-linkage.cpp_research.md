# Research: sources/llvm-project/clang/test/CIR/func-linkage.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/func-linkage.cpp`
Purpose: compares CIR and LLVM linkage emission for functions with external, declaration-only, static, inline, and anonymous-namespace linkage. Important symbols: `a`..`f`, `reference_funcs`; checks cover CIR flags like `dso_local`, `internal`, `private`, `linkonce_odr`, `comdat`. Dependencies/integration: tests symbol linkage mapping from C++ semantics into CIR and LLVM. Risks/study notes: declarations like `extern void b();` are emitted as CIR function declarations with `private` visibility markers, so this is useful when auditing CIR’s declaration syntax.
