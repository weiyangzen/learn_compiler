# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/metafunctions.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/metafunctions.cpp`
Purpose: a grab-bag of common variadic metaprogramming patterns used as Sema coverage. Important pieces are counting packs, transforming template-template arguments, arithmetic over `int...`, recursive summation, index construction, template-template application, function-type arity extraction, and recursive replacement in nested templates; risks are concentrated in the few intentional warning/error checks (`R(Types......)`, undefined `Arity` instantiation), while most of the file is positive metaprogramming smoke coverage.
