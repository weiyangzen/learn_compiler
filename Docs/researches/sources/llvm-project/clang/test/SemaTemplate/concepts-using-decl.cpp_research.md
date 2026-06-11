# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-using-decl.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-using-decl.cpp`
Purpose: C++20 semantic test for how `using` declarations interact with constrained member functions and overload hiding in inherited classes.

- Configuration: `%clang_cc1 -std=c++20 -verify`; expected diagnostics are encoded inline with `expected-error` / `expected-note`.
- Important symbols: `False`, `IsEmpty`, `Opaque<n>`, `expect`, and grouped namespaces such as `base_members_not_hidden`, `base_members_hidden`, `same_contraint_at_different_place`, `more_constrained`.
- Dependencies: pure front-end semantics only; no library dependency beyond core language concepts / requires clauses.
- Integration role: exercises overload resolution, partial ordering, hiding, and ambiguity rules when base members are imported with `using` and derived members add equivalent or stronger constraints.
- Risks: several cases are marked as regressions / known limitations (`FIXME(GH58571)`, `GH146614`), so behavior here is tightly coupled to Clang’s interpretation of constraint equivalence and member hiding.
- Study notes: compare cases where constraints are syntactically moved (`template<IsEmpty T>`, trailing `requires`, separate `requires`) versus logically identical; the file distinguishes “not hidden”, “hidden”, “ambiguous”, and “more constrained” outcomes.
