# Research: sources/llvm-project/clang/include/clang/Basic/TargetCXXABI.def

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TargetCXXABI.def`
- Purpose: X-macro catalog of supported target C++ ABI families, split into generic `CXXABI`, `ITANIUM_CXXABI`, and `MICROSOFT_CXXABI` cases. Entries document notable ABI deviations for ARM, iOS, AArch64, WebAssembly, Fuchsia, XL, and Microsoft.
- Dependencies/integration/risk: consumed by other code to generate enums/string mappings/feature switches for target ABI selection. It is configuration-critical: changing names or membership alters target ABI dispatch, and the comments show that these entries carry semantic promises about member pointers, constructors/destructors, guard variables, cookies, and RTTI behavior.
