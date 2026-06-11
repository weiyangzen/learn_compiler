# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-base-member-init.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-base-member-init.cpp`
Purpose: verifies member/base initializer syntax works with dependent base classes and dependent member types.

- Configuration: `%clang_cc1 -fsyntax-only -verify`, no diagnostics.
- Important symbols: `Y : X<T>::X`, `B1 : A1`, `B2/B3`, `PR6062::A`, `X0 : T::template apply<U>`, `PR7698::A`.
- Dependencies: dependent base/member construction syntax, especially qualified base initializers.
- Integration role: acceptance coverage for forms that previously triggered parse/Sema failures when the initialized base/member type was dependent.
- Risks: mostly parser + dependent-name handling.
- Study notes: `PR6062::A` is the richest example, using both `T::type` and `U::other_type` in initializer lists.
