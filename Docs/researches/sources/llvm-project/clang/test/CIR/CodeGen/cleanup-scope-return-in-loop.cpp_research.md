# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-return-in-loop.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-return-in-loop.cpp`
Purpose: regression for loop bodies where a destructor-bearing local is followed by `continue` and `return`, stressing scope termination and cleanup-pop interactions. Important symbols are `Struk`, `check()`, and `test_cleanup_return_in_loop`; the CIR checks look for a properly terminated `cir.scope`/`cir.cleanup.scope` around the `for` body, while LLVM checks require a cleanup block with a dispatch `switch`. Dependencies/integration: both CIR-lowered LLVM and normal LLVM are checked with the same `LLVM` prefix, so the file is asserting semantic parity rather than representation diversity. Risks/study notes: fragile area is empty-block erasure or lexical-scope cleanup popping accidentally deleting terminators or misrouting loop control flow.
