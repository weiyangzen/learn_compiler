# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-late-instantiation.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-late-instantiation.cpp`
Purpose: verifies that an undefined `constexpr` function template can still be called at runtime before its later definition, but not in a constant initializer. `foo<T>` is declared, used in `main`, then defined afterward. Integration role is declaration-order and constant-evaluation correctness; risk is rejecting the runtime call or missing the undefined-function constexpr note.
