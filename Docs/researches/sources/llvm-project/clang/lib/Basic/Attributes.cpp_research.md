# Research: sources/llvm-project/clang/lib/Basic/Attributes.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/Attributes.cpp`
Implementation of attribute-name normalization, attribute existence queries, parsed-kind lookup, spelling selection, and typo correction support.

Important symbols:
- `canonicalizeScopeName` and `canonicalizeAttrName` normalize GNU/Clang scope spellings and `__foo__` forms.
- `clang::hasAttribute(...)` consults generated tables plus plugin-provided attribute handlers, with a hardcoded OpenMP special case for `omp::directive` and `omp::sequence`.
- `AttributeCommonInfo` methods compute normalized names/ranges, parsed kinds, spelling-list indices, and C++11 attribute argument constraints.
- `tryGetCorrectedScopeName` / `tryGetCorrectedAttrName` use `SimpleTypoCorrection` against generated spelling tables.

Dependencies/integration:
- Relies on generated `.inc` files for attribute metadata and parsing behavior.
- Integrates plugin attributes through `getAttributePluginInstances()`.

Risks/study notes:
- Normalization is syntax-sensitive; GNU/C++11/C23/HLSL paths differ.
- Several behaviors are table-driven, so visible control flow is only part of the full attribute system.
