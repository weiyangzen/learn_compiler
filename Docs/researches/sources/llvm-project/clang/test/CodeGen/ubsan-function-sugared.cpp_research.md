# Research: sources/llvm-project/clang/test/CodeGen/ubsan-function-sugared.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-function-sugared.cpp`
Purpose: tests function sanitizer metadata and call-site checks for sugared/deduced function types. `fun` gets `!func_sanitize`, and `caller` reads the metadata prefix before indirect call; risk is hash mismatch due to ABI naming or sugared type canonicalization.
