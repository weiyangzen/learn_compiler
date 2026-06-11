# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause-templates.cpp

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause-templates.cpp`
- Purpose: template-instantiation regression test for OpenACC `private` recipe generation and use on dependent C++ types.
- Important configuration: same x86_64 CIR OpenACC compile path with direct `FileCheck`.
- Important symbols: `CopyConstruct`, `NonDefaultCtor`, `HasDtor`, generated `acc.private.recipe` symbols, template `dependent_version`, and `use`.
- Dependencies and integration role: validates type-driven private initialization semantics in CIR. `NonDefaultCtor` recipes explicitly call the default constructor in `init`; `HasDtor` recipes add a `destroy` block; trivial types only allocate storage.
- Coverage highlights: recipe definitions and actual `acc.private` use in one templated `parallel` region.
- Risks: as with firstprivate templates, recipe symbol names and exact constructor/destructor lowering are brittle.
- Study notes: `private` differs from `firstprivate` here by having no copy block at all; the recipe only describes initialization and optional destruction of the new private instance.
