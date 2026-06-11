# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-align_value-on-paramvar.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-align_value-on-paramvar.cpp`
Purpose: same attribute family as the previous file, but on a function parameter rather than a struct field. Important symbols/configuration: parameter `__attribute__((align_value(0x100000000))) char **x` in `passthrough`. Dependencies/integration: without sanitization the parameter itself is emitted with an IR `align` attribute; with sanitization Clang strips the IR promise and reifies it as a checked assumption in the body. Risks/study notes: this file shows the compiler’s “don’t promise unchecked alignment to IR when UBSan must validate it first” behavior.
