# Research: sources/llvm-project/clang/test/CodeGen/memtag-globals.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memtag-globals.cpp`
Purpose: IR-level counterpart for MemTag globals plus ignorelist and attribute suppression. Key symbols/config: `sanitize_memtag` global attr, `no_sanitize("memtag")`, `disable_sanitizer_instrumentation`, ignorelists included from `Inputs`, static locals, string literal, and external global; integration role is frontend marking policy coverage before AsmPrinter filtering; study note is section-based exclusions are not removed here, which the comments explicitly call out.
