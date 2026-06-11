# Research: sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-constrained.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-constrained.c`
- Purpose: checks strict-FP lowering for SSE square-root intrinsics and confirms assembly stability between constrained and unconstrained IR.
- Key symbols/config: `STRICT`, `#pragma float_control(except, on)`, `_mm_sqrt_ps`, `_mm_sqrt_ss`; run lines compare default vs `-ffp-exception-behavior=maytrap` and IR vs asm.
- Dependencies/integration: depends on `<immintrin.h>` and x86 target registration; validates that AST-level float-control metadata overrides command-line defaults.
- Risks/study notes: integration point is Clang’s strictfp plumbing, not the x86 backend; scalar-lane intrinsics preserve upper lanes via extract/insert patterns.
