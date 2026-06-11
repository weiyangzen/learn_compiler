# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/injected-class-name.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/injected-class-name.cpp`
Purpose: checks that out-of-line declarations/definitions involving variadic templates compute the injected-class-name correctly. `X0` primary/specialized templates, nested `Inner`, and `rdar8848837::X` / `X1` cover return types and current-instantiation rebuilding for function-type partial specializations; the file is pure positive coverage for name matching and dependent spelling.
