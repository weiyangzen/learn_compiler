# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-operator-new-delete.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-operator-new-delete.cpp`
- Purpose: tests builtin allocation/deallocation expressions `__builtin_operator_new` / `__builtin_operator_delete` and their selected overload attributes.
- Key pieces: replaceable global `operator new/delete` declarations, template overload to stress overload resolution, `std::align_val_t`, `std::nothrow_t`, and tests for basic, aligned, and sized delete paths.
- Integration / risks / study notes: ensures builtins still hit replaceable operators, preserve `noalias`/`builtin`/`nobuiltin` attributes, and respect `-faligned-allocation` / `-fsized-deallocation`; brittle to mangled operator names and attribute spelling.
