# Research: sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.cpp`
Purpose: verifies that `-fno-escaping-block-tail-calls` does not disable tail-call optimization for a known non-escaping block loaded from PCH. It depends on `no-escaping-block-tail-calls.h` and checks emitted LLVM IR for a `tail call` inside the block invoke helper. Integration role is preservation of semantic noescape information through PCH.
