# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-mangle.cpp

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-mangle.cpp`
- Purpose: verifies C++ mangling for `__bf16` parameters on LoongArch.
- Important symbols/integration: single function `foo(__bf16)` expected as `_Z3fooDF16b`. Study note: small but important for ABI/link compatibility, distinct from type lowering.
