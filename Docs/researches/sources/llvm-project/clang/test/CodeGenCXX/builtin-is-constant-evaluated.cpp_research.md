# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-is-constant-evaluated.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-is-constant-evaluated.cpp`
- Purpose: broad semantic regression test for `__builtin_is_constant_evaluated` / `std::is_constant_evaluated` in functions, globals, arrays, new-expressions, references, IR folding, and destructor contexts.
- Key pieces: `f()`, `foo()`, globals `p/p2/q/b/c/a/ir`, array/new tests, `DestructorBCE`, and `test_dtor_bce_*`; `CONSTINIT` uses `require_constant_initialization`.
- Integration / risks / study notes: checks constant vs dynamic initialization boundaries, VLA/static allocation choices, and when destructor code should exist at all; brittle because it depends on exact ctor/dtor elision and global-init lowering decisions.
