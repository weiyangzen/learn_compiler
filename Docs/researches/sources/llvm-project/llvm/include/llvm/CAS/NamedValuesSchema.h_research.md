# Research: sources/llvm-project/llvm/include/llvm/CAS/NamedValuesSchema.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/NamedValuesSchema.h`
- Purpose: declares a CAS schema for an ordered collection of uniquely named child references, plus typed proxy/builder APIs.
- Key symbols: `NamedValuesEntry`, `NamedValuesSchema`, nested `Builder`, and `NamedValuesProxy` with iteration, indexed access, and name lookup.
- Integration/risk/study: names live in the root node so children can be demand-loaded by name; ordering is lexicographic by `Name`, uniqueness is expected rather than encoded in the type system, so builder/constructor behavior is important to verify in implementation.
