# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-constant-p.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-constant-p.cpp`
- Purpose: regression test for `__builtin_constant_p` in C++ CodeGen, especially non-scalar arguments, GNU statement expressions, and cases with nominal side effects.
- Key pieces: `is_constant<T>`, wrapper type `numeric<T>`, `with_dtor`, `do_not_call`, and `bcp*` functions; dual RUN lines also exercise `-fexperimental-new-constant-interpreter`.
- Integration / risks / study notes: verifies CodeGen folds to constants without emitting destructor calls or VLA-bound side effects; brittle around `CHECK-NOT` expectations and exact `ret i1 false` lowering.
