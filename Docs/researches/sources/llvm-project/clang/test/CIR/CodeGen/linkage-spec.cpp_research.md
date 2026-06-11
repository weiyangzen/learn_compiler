# Research: sources/llvm-project/clang/test/CIR/CodeGen/linkage-spec.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/linkage-spec.cpp`
- Purpose: checks linkage-spec handling and mangling under nested `extern "C"` / `extern "C++"` blocks.
- Important symbols/configuration: top-level and nested functions such as `TopLevelC`, `ExternCpp_C`, `ExternC_Cpp_Cpp`; CIR checks only symbol spellings.
- Dependencies/integration: purely frontend-to-symbol integration; verifies the selected language linkage determines whether names are mangled.
- Risks/study notes: nested linkage blocks are the main edge case; this file is a concise map of how local overrides should dominate enclosing linkage scopes.
