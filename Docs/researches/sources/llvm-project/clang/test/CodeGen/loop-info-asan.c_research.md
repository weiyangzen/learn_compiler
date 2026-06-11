# Research: sources/llvm-project/clang/test/CodeGen/loop-info-asan.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/loop-info-asan.c`
Purpose: regression test that CodeGen of deeply nested infinite loops does not trigger a use-after-free in `LoopInfo`. There are no FileCheck patterns beyond successful compilation, and the only symbol is `a()`. Integration role: this is a crash-safety harness for LLVM analysis lifetime handling during frontend-generated IR. Study note: the value is purely structural; the pathological loop nest is the test.
