# Research: sources/llvm-project/clang/test/SemaCXX/typedef-redecl.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typedef-redecl.cpp`
Negative Sema test for typedef redeclaration and name-kind conflicts. It checks same-scope typedef collisions (`REALLY_INT` changed from `int` to `float`), member typedef redefinition inside `struct X`, typedef-vs-struct conflicts (`Y`, `Y2`), typedef-vs-function collisions (`f`, `f2`), and bad operator typedef syntax in `PR7462`. The template cases in `PR11630` are important: array typedefs whose bounds depend on template values must be compared structurally, and differing dependent extents should trigger redefinition errors at instantiation time. Integration role is semantic name lookup/redeclaration checking and good source-location notes. Risk is mostly around dependent-type canonicalization and preserving correct “previous definition is here” diagnostics.
