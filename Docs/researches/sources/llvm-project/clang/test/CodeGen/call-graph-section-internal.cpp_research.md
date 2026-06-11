# Research: sources/llvm-project/clang/test/CodeGen/call-graph-section-internal.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/call-graph-section-internal.cpp`
Purpose: ensures Clang does not attach `!callee_type` metadata to indirect virtual calls involving internal-linkage types from an anonymous namespace, because their type metadata form would violate LLVM verifier expectations. Important symbols/configuration: anonymous-namespace classes `a`/`b`, virtual call in `a::d()`, helper `f()`, and outer `test()`. Dependencies/integration: tied to experimental call-graph metadata generation and LLVM verifier constraints around internal type IDs. Risks/study notes: this is a negative regression test; the absence of metadata is the desired behavior.
