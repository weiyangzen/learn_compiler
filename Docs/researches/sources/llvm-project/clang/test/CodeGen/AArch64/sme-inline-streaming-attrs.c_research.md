# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-inline-streaming-attrs.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-inline-streaming-attrs.c`
- Purpose: semantic verification test for diagnostics on `always_inline` SME functions with mismatched caller streaming attributes.
- Important symbols/config: preprocessor selects `TEST_NONE`, `TEST_COMPATIBLE`, `TEST_STREAMING`, or `TEST_LOCALLY`; expected diagnostics are embedded as `expected-error` / `expected-warning`.
- Dependencies/integration: uses `-verify` instead of `FileCheck`; probes plain, streaming-compatible, streaming, locally-streaming, and `__arm_new("za"/"zt0")` callees.
- Risks/study notes: this guards frontend diagnostic policy rather than IR; important distinction is warning for “may change runtime behaviour” versus hard error for incompatible streaming state or new ZA/ZT0 state.
