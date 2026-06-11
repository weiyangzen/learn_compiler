# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-throwing-dtor.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-throwing-dtor.cpp`
Purpose: exercises a potentially throwing destructor (`noexcept(false)`) through high-level CIR, flattened CIR, CIR-lowered LLVM, and OGCG EH codegen. Important symbols are `ThrowingDtor`, `cir-opt --cir-flatten-cfg`, `cir.try_call`, EH cleanup blocks, `cir.eh.initiate`, and `cir.eh.terminate`; the checks require normal-path destruction as a plain call and unwinding-path destruction as a second potentially-throwing call that terminates on failure. Dependencies/integration: depends on C++ exceptions, the CIR flattening pass, and Itanium-style LLVM EH runtime hooks such as `__gxx_personality_v0` and `__clang_call_terminate`. Risks/study notes: high-value file for EH correctness because it distinguishes non-throwing cleanup code from cleanup-during-unwind semantics; a mistaken `nothrow` annotation or missing terminate edge is a behavioral bug, not just formatting drift.
