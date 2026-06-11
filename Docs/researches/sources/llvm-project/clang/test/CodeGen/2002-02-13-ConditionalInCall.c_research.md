# Research: sources/llvm-project/clang/test/CodeGen/2002-02-13-ConditionalInCall.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-ConditionalInCall.c`
Purpose: regression for ternary expressions inside call arguments. Key code is `foo(x, x ? 1.0 : 12.5, 1.0f);`; integration is compile-only; study note is this guards mixed-type conditional lowering in argument evaluation.
