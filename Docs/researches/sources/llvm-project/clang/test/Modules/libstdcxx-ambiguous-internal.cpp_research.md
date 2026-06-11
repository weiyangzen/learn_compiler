# Research: sources/llvm-project/clang/test/Modules/libstdcxx-ambiguous-internal.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/libstdcxx-ambiguous-internal.cpp`
Purpose/role: checks that ambiguous internal-linkage entities across submodules warn rather than hard-error in this libstdc++-style scenario. Important symbols/configuration: building module `std` twice, second time with `-fmodules-local-submodule-visibility -DAMBIGUOUS`; expected warnings for internal `f` and `n`. Dependencies/integration: `%S/Inputs/libstdcxx-ambiguous-internal/module.modulemap`. Risks/study notes: ambiguity policy for internal linkage is deliberately softer here; diagnostics are still important for user visibility.
