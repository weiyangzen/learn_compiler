# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-expanded-type-constraint.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expanded-type-constraint.cpp`
Purpose: tests instantiation of expanded constrained template parameter lists (`same_as<Ts>...`, `either<Ts, Us...>...`) and resulting notes. Key symbols are concepts `same_as`/`either` and `T<Ts...>::foo` / `T::S<Us...>::foo`; integration is pack-expanded type constraints and diagnostics.
