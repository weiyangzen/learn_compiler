# Research: sources/llvm-project/clang/test/Driver/invalid-version.cpp

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/invalid-version.cpp`
Purpose: validates target-triple version parsing, especially rejecting Android-style suffixes like `androidS` and accepting valid Android/WASI triples. Important checks are normalized triples in `-###` output and exact invalid-version diagnostics; integration role is target parsing/sanitization at driver entry. Study note: it also documents accepted WASI spelling variants.
