# Research: sources/llvm-project/clang/test/CodeGen/AArch64/vpcs.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/vpcs.c`
- Purpose: validates `aarch64_vector_pcs` calling convention lowering and diagnostics across C, C++, and an unsupported i686 target. It checks both declaration/call sites (`f`, `g`) and definition lowering (`h`).
- Important symbols/integration: `__attribute__((aarch64_vector_pcs))`, mangled C++ names, and `expected-warning` annotations. Risk/study note: this is a small ABI smoke test, so failures usually mean frontend attribute handling or IR calling-convention tagging changed, not target codegen details.
