# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_messages.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_messages.cpp`
- Purpose: negative semantic test for `private(...)` and `allocate(...)` clauses on `distribute parallel for`, including class members, references, incomplete types, threadprivate symbols, and constructor accessibility.
- Important symbols: `S4`, `S5`, `S6<T>`, and `S7<T>` are crafted so member access, private constructors, and `this->a`/`T::a` forms exercise current-class-member rules; threadprivate globals `h` and namespace alias `B::x` test forbidden privatization of thread-local storage.
- Coverage: bad syntax for `private`, missing/extra expressions, non-variable expressions, forward declarations (`S1`), array subscripts like `argv[1]`, duplicate private member spellings, invalid `private(s.a)`, forbidden `nowait`, and malformed `allocate(...)` parsing in constructors.
- Dependencies/configuration: runs under both `-fopenmp` and `-fopenmp-simd` with `-verify`; warnings about non-trivially-copyable mapping on target regions are part of expected output.
- Integration role: protects semantic analysis for data-sharing clauses on the combined directive, especially interaction with C++ access control and target mapping assumptions.
- Risks: many diagnostics depend on exact ownership rules for “data member of current class” and on how OpenMP target regions warn about non-trivially-copyable types. Template instantiation notes from `s6 = s6_0`, `s7 = s7_0`, and `foomain<int,char>` are part of the contract.
- Study notes: this file is a good map of what Clang accepts as a privatizable lvalue on combined directives versus what it rejects once the expression refers to another object, a namespace alias, or threadprivate storage.
