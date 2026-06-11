# Research: sources/llvm-project/clang/test/CodeGen/alloc-token-inline.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-token-inline.c`
Purpose: checks that alloc-token lowering still occurs when a malloc-like wrapper is inlined, and that metadata encodes the allocated type name. Important symbols/config: inline `wrapper`, `always_inline`, external helpers, call to `__alloc_token_malloc(..., 2689373973731826898)`, and metadata `!{!"int", i1 false}`; integration is sanitizer instrumentation after inlining plus metadata preservation. Risks/study notes: inlining can hide the original allocation context, so this guards the pass ordering and propagation of type-token metadata.
