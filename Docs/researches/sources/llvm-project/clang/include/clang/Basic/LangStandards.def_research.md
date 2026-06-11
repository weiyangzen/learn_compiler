# Research: sources/llvm-project/clang/include/clang/Basic/LangStandards.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/LangStandards.def`
- X-macro data table enumerating all supported language standards, aliases, deprecated aliases, feature flags, and version codes.
- Important content:
  - `LANGSTANDARD(...)` rows for C, GNU C, C++, GNU C++, OpenCL, C++ for OpenCL, and HLSL dialects.
  - `LANGSTANDARD_ALIAS` and `LANGSTANDARD_ALIAS_DEPR` capture accepted spellings like `c++03`, `gnu2x`, `cl`, `CLC++2021`.
  - Draft standards use placeholder version codes such as `202400` for `c2y` and `c++2c`.
- Dependencies/configuration:
  - Requires caller-defined macros.
  - Feature expressions reference `LangFeatures` bits like `C23`, `GNUMode`, `HexFloat`.
- Integration role:
  - Drives enum generation, standard-name lookup, descriptions, and version/feature metadata without duplicating tables in C++.
- Risks:
  - Any reordering or renamed IDs changes generated enums.
  - Alias/deprecation handling is centralized here; parser diagnostics depend on this file being accurate.
- Study notes:
  - Compare this table against `LangStandard` helper methods to see how flags translate into language semantics.
