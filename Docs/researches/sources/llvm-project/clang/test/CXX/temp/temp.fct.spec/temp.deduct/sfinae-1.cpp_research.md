# Research: sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/sfinae-1.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/sfinae-1.cpp`
Purpose: basic positive SFINAE coverage. `is_class` uses pointer-to-member detection, and `instantiation_order1::f` ensures `enable_if<sizeof(T)==17>` blocks instantiation before `it_is_a_trap<T>::type` is looked up; the key study note is substitution short-circuiting order.
