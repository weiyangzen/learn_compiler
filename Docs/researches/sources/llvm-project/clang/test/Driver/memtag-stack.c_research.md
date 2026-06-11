# Research: sources/llvm-project/clang/test/Driver/memtag-stack.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/memtag-stack.c`
Purpose: checks that the StackSafety pass meaningfully reports safe allocas only when optimization is enabled for AArch64 memtag-stack builds. `CHECK-NO-SAFETY` ensures no report at `-O0`; `CHECK-SAFETY` expects concrete range info for `foo`. Integration role: validates pass scheduling rather than driver flag plumbing. Study note: `-mllvm -stack-safety-print=1` is the key inspection hook.
