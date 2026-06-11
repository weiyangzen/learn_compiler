# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause-templates.cpp

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause-templates.cpp`
- Purpose: template-instantiation regression test for OpenACC `firstprivate` recipe generation and use with dependent C++ types.
- Important configuration: `RUN` line targets x86_64 Linux triples and emits CIR directly to stdout for `FileCheck`.
- Important symbols: types `CopyConstruct`, `NonDefaultCtor`, `HasDtor`; generated `acc.firstprivate.recipe` symbols for each type and for `int`; template `dependent_version`; use-site `use`.
- Dependencies and integration role: depends on C++ special member semantics being reflected in CIR recipe generation. Copy constructors become `cir.call` in recipe `copy`; trivially copied/non-copy-ctor-driven cases use `cir.copy`; destructible types get a `destroy` region with destructor call.
- Coverage highlights: recipe definitions plus actual `acc.firstprivate` op emission inside a templated OpenACC region, using bound recipe symbols resolved from instantiated types.
- Risks: recipe symbol spelling is ABI-sensitive (`_ZTS...` typeinfo-style names), so mangling changes or recipe naming refactors will cascade into failures.
- Study notes: this file isolates the type-traits side of `firstprivate`. The important distinction is between recipe generation and recipe consumption: both are checked in one file, but only for scalar/object cases, not array slices.
