# Research: sources/llvm-project/clang/test/Lexer/has_feature_cxx_abi_relative_vtable.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_cxx_abi_relative_vtable.cpp`
Purpose: verifies `__has_feature(cxx_abi_relative_vtable)` only in C++ mode when the experimental relative-vtable flag is enabled. Important symbols/config: same source is run as C++ and C, with and without `-fexperimental-relative-c++-abi-vtables`. Dependencies/integration: feature exposed via PP is both language- and flag-dependent. Risks/study notes: prevents leaking a C++ ABI feature into C mode.
