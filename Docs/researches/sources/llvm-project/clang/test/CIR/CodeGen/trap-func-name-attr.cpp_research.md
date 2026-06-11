# Research: sources/llvm-project/clang/test/CIR/CodeGen/trap-func-name-attr.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/trap-func-name-attr.cpp`
Purpose: tests propagation of `-ftrap-function=trap_func` into call-site attributes rather than function definitions. Important symbols are `normal`, `trap_func`, and `caller`; CIR checks look for `trap_func_name = "trap_func"` on `cir.call`, while LLVM checks look for `"trap-func-name"="trap_func"` on call attributes only. Dependencies: `x86_64`, `-ftrap-function=trap_func`, and CIR/LLVM output. Integration role: it validates frontend option plumbing into IR metadata/attributes used by later trap lowering. Risk/study note: the test explicitly guards against accidental pollution of callee function attributes, so it is good for catching attribute placement regressions.
