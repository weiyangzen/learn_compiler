# Research: sources/llvm-project/clang/test/SemaTemplate/pack-deduction.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/pack-deduction.cpp`
Large suite for variadic pack deduction and pack-length mismatch diagnostics. It covers nested pack patterns (`f1`, `f2`), substitution failure with `A<Ts...>`, expression packs in `decltype`, partial-specialization-related pack use, fully expanded NTTP packs in member templates, mixed fixed/variadic packs, explicit specialization of nested templates, and alias-pack bugs (`GH17042`). Integration role is core pack deduction semantics; risk is very high because many notes depend on exact pack-length reasoning.
