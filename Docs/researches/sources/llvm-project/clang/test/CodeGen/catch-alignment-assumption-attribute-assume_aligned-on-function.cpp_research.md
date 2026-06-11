# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-assume_aligned-on-function.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-assume_aligned-on-function.cpp`
Purpose: simpler function-return attribute `assume_aligned(128)` test with and without sanitization. Important symbols/configuration: `passthrough` and `caller`. Dependencies/integration: same caller-side contract pattern as the two-parameter variant, but with zero offset and optional direct `align 128` on the call result in non-sanitized IR. Risks/study notes: best baseline for this attribute family.
