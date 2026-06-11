# Research: sources/llvm-project/clang/test/SemaTemplate/current-instantiation.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/current-instantiation.cpp`
Purpose: verifies canonical-type identity rules for members of the current instantiation versus unknown specializations.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X0`, partial specialization `X0<T*, U*>`, nested classes `X1`/`X2`, and later namespaces for constant members, dependent expressions, and typo recovery.
- Dependencies: current-instantiation semantics from [temp.type]/[temp.dep.type], plus dependent base/member resolution.
- Integration role: ensures redeclaration checking correctly recognizes equivalent dependent types written through different current-instantiation spellings.
- Risks: highly type-system-sensitive; small canonicalization changes can flip redeclaration versus distinct-overload behavior.
- Study notes: the repeated `f0`..`g8` pattern is deliberate: same logical type expressed via `X0::T_type`, `X0<T,U>::T_type`, nested typedefs, and partial-specialization aliases.
