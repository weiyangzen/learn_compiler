# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/partial-ordering.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/partial-ordering.cpp`
Purpose: positive tests for partial ordering of class partial specializations and function templates involving packs. `X1<tuple<...>>` specializations differentiate ordinary, ref-pack, and head-ref forms, while `f0` / `f1` / `f2` show overload resolution against variadic vs fixed/ellipsis alternatives; integration is overload ranking and specialization ordering.
