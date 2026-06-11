# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-assume_aligned-on-function-two-params.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-assume_aligned-on-function-two-params.cpp`
Purpose: tests function-return attribute `assume_aligned(0x100000000, 42)` and caller-side validation of both alignment and offset. Important symbols/configuration: attributed `passthrough(char **x)` and `caller(x)`; IR checks subtract the offset before masking. Dependencies/integration: maps source attribute to `llvm.assume` with an `"align"` bundle carrying both alignment and offset, plus UBSan alignment-assumption metadata. Risks/study notes: the offset variant is the important wrinkle; it models “pointer is aligned after subtracting N”.
