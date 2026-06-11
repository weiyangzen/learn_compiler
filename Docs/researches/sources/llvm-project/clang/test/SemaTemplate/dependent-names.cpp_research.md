# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-names.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-names.cpp`
Purpose: broad regression suite for dependent-name lookup, qualification, ADL, injected-class-name use, `template` disambiguator rules, and dependent base/member access. Key symbols include `Base`/`Derived*`, `PR10053` ADL cases, `DependentUnresolvedUsingTemplate`, `TransformDependentTemplates`, and `TransformNestedName`; integration is through `-verify` diagnostics on instantiation and lookup paths, with risk concentrated in parser heuristics and delayed lookup producing wrong candidate selection or bogus notes.
