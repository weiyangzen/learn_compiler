# Research: sources/llvm-project/clang/test/CodeGen/memtag-globals-asm.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memtag-globals-asm.cpp`
Purpose: large assembly-level test for AArch64 Android MemTag globals instrumentation. Key symbols/config: `.memtag` directives, many global/local/static/TLS/class/union/string/constructor cases, GOT-based accesses in `f`, and exclusions for zero-sized, const, TLS, and special-section objects; integration role is AsmPrinter/backend-facing coverage for which globals are tagged and how tagged globals are referenced; risk/study note is this file encodes policy boundaries, so section placement, constantness, TLS model, and GOT indirection are all important.
