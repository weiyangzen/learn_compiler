# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-template-template-param.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-template-template-param.cpp`
- Purpose: tests C++2c template-template parameters that accept variable templates and concepts, plus constrained uses of such parameters.
- Important symbols: `S1`–`S4` with `template<template<...> auto/concept>` forms; variable templates `Var`, `Var2`; concepts `C`, `CI`; repeated `S`/`SArg` constrained-placeholder patterns; default-argument and normalization regressions.
- Dependencies/configuration: `-std=c++2c`, `-verify`.
- Integration role: exercises parser and semantic matching for non-type/template/concept template-template arguments, including arity/defaults and constrained placeholders.
- Risks/study notes: many diagnostics pivot on “refers to variable template vs concept vs type template”; normalization/ambiguity cases mirror concept-subsumption issues elsewhere.
