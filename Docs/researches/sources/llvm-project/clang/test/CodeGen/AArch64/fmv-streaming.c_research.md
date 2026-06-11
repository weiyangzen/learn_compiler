# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-streaming.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-streaming.c`
- Purpose: CodeGen test for AArch64 function multiversioning combined with SME streaming attributes; verifies both cloned/versioned definitions and caller call-site attributes in emitted LLVM IR.
- Important symbols/configuration: `__arm_locally_streaming`, `__arm_streaming`, `__arm_streaming_compatible`, `target_clones("sve","simd")`, `target_version("sme2")`, `target_version("default")`; `RUN` uses `-target-feature +sme`.
- Dependencies: no headers; relies on Clang AArch64 attribute lowering and `FileCheck` patterns for IR attributes like `"aarch64_pstate_sm_body"`, `"aarch64_pstate_sm_enabled"`, and `"aarch64_pstate_sm_compatible"`.
- Integration role: covers ABI/codegen rules for how FMV variants inherit or combine streaming mode, and how normal/streaming/streaming-compatible callers annotate call sites when dispatching to multiversioned callees.
- Risks/study notes: this is sensitive to exact attribute composition and resolver naming (`._Msve`, `._Msimd`, `.default`); useful study point is the distinction between function body state (`sm_body`) and call-site requirements (`sm_enabled` vs `sm_compatible`).
