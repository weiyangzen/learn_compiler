# Research: sources/llvm-project/clang/test/Headers/sgxintrin.c

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/sgxintrin.c`
Purpose: verify SGX intrinsics map to the expected `encls`, `enclu`, and `enclv` inline asm forms. Important symbols/config: `test_encls`, `test_enclu`, `test_enclv`, `-target-feature +sgx`, dual 32/64-bit FileCheck patterns for register tuple sizes. Dependencies: `<immintrin.h>`, `<stdint.h>`, `<stddef.h>`. Integration role: checks low-level ABI between header intrinsics and backend IR emission. Risks/study: tightly bound to asm constraint strings and architecture-specific register widths.
