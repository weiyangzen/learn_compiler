# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-base-classes.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-base-classes.cpp`
Purpose: semantic suite for dependent base classes, required `template` disambiguators, member lookup through dependent bases, ambiguity, and current-instantiation interactions.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X0/X1/X2`, `PR6031::HasDepBase`, `Ambig::Derived`, `PR6081::B/C`, `PR5812::Derived`, `GH13826::A<T>::B`.
- Dependencies: dependent base lookup, `typename`/`template` disambiguation, ambiguous inherited members.
- Integration role: ensures Clang distinguishes dependent-base lookup from ordinary lookup and diagnoses missing disambiguators or missing members correctly.
- Risks: lookup in dependent bases is notoriously fragile; false eager lookup can over-diagnose.
- Study notes: `HasDepBase` versus `NoDepBase` is the clearest comparison; `Ambig` shows ambiguity across different base members of same name.
