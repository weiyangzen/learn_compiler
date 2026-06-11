# Research: sources/llvm-project/clang/test/SemaCXX/type-traits-ms-extensions.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-traits-ms-extensions.cpp`
Purpose: validates Microsoft-style traits/extensions, especially `__is_final` / `__is_sealed`, and C-mode `__is_destructible`. Important symbols: `FinalClass`, `SealedClass`, `PotentiallyFinal/Sealed`, `HasAnonymousUnion`, and C-path `struct s1/s2`. Dependencies/integration: depends on `-fms-extensions`; in C++ it is `expected-no-diagnostics`, while the C run checks incomplete-type trait rejection. Risks/study notes: shows Clang intentionally aliases/sees `final` as “sealed” for these builtins.
