# Research: sources/llvm-project/clang/test/Driver/print-multiarch.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-multiarch.c`
Purpose: asserts `-print-multiarch` is unsupported. The only important symbol is the error text, checked under an x86_64 Linux target. Integration role: locks in a deliberate non-GCC-compatible behavior. Risk/study note: if support is ever added, this test must be removed or inverted.
