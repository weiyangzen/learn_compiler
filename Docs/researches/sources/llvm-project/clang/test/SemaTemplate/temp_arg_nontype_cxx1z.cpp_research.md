# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx1z.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx1z.cpp`
Massive C++17 NTTP suite centered on `auto` NTTPs, converted constant expressions, arrays/functions/pointers-to-members, class template partial ordering with deduced NTTP types, `decltype(auto)` NTTPs, structural identity, function conversion, dependent references, and many regression namespaces. Key areas are `Auto::Basic/Chained/DecltypeAuto/Decomposition/Variadic`, `PtrMem`, `TypeSuffix`, `PR48517`, `PR47792`, and nested templates using `auto`. Integration role is core support for C++17 NTTP generalization; risk is extremely high because type deduction of NTTPs affects specialization identity and overload ordering.
