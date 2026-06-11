# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall.c`
- Purpose: baseline indirect-call CFI metadata test for unprototyped C functions on Itanium and MSVC ABIs.
- Important symbols/configuration: functions `f`, `g`, declaration `xf`; trap mode only.
- Dependencies/integration: checks definition and declaration `!type` metadata, indirect-call `llvm.type.test`, and ABI-specific mangled type strings with generalized variants.
- Risks/study notes: this is the simplest reference for `cfi-icall` metadata emission before adding cross-DSO or normalization options.
