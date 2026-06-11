# Research: sources/llvm-project/clang/test/CIR/global-var-linkage.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/global-var-linkage.cpp`
Purpose: linkage mapping test for globals in CIR and LLVM. Important symbols: `aaaa`, `bbbb`, `cccc`, `dddd`, `reference_vars`; covers external, static/internal, inline/linkonce_odr, and `[[gnu::selectany]]` weak_odr comdat. Dependencies/integration: frontend symbol semantics to CIR global op attributes. Risks/study notes: compact reference for how C++ storage/linkage attributes appear textually in CIR.
