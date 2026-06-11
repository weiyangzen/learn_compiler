# Research: sources/llvm-project/clang/test/SemaTemplate/argument-dependent-lookup.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/argument-dependent-lookup.cpp`
No-diagnostics ADL regression focusing on `&T::value` in templates. `A<T>::x` must use ADL to find overloaded `operator&` for `B<X1>` and enum `X2::value`, but must not accidentally instantiate unrelated templates for `Y1`/`Y2` where plain built-in address-of applies. Integration role is careful separation of ADL-triggered operator lookup from non-ADL member pointer formation.
