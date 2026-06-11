# Research: sources/llvm-project/clang/test/CodeGen/cmse-clear-return.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cmse-clear-return.c`
- Purpose: CMSE companion test for nonsecure-entry return-value scrubbing.
- Important symbols/configuration: many aggregate return types (`T0`..`T17`, `T21`) and `__attribute__((cmse_nonsecure_entry))`; comments encode masks for LE/BE and optimized/unoptimized expectations.
- Dependencies/integration: checks return-value masking, special optimized `i24` loads for 3-byte packed objects, and ABI differences for float aggregates under soft/hard float.
- Risks/study notes: another security-boundary ABI test; the file is useful as a catalog of how Clang sanitizes return registers to avoid leaking padding bits.
