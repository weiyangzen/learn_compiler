# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-alloc_align-on-function.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-alloc_align-on-function.cpp`
Purpose: constant-alignment variant of the previous test, with `alloc_align(2)` and a constant call-site argument `128`. Important symbols/configuration: same `passthrough`, simpler `caller(char **x)` that passes `128`. Dependencies/integration: without sanitization Clang can emit `call ... align 128`; with sanitization it drops that direct IR promise and reconstructs it via runtime check plus `llvm.assume`. Risks/study notes: useful comparison with the variable-alignment case to see when IR can carry a static `align` on the call result.
