# Research: sources/llvm-project/clang/test/CIR/CodeGen/try-catch-all-with-cleanup.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/try-catch-all-with-cleanup.cpp`
Purpose: tests exception regions that combine object cleanup with `catch(...)` and mixed typed/catch-all handlers, both before and after CIR CFG flattening. Important symbols are `mayThrow`, `S`, `test_catch_all_with_cleanup`, and `test_catch_all_and_specific_with_cleanup`; CIR uses `cir.try`, `cir.cleanup.scope`, `cir.begin_catch`, `cir.end_catch`, `cir.eh.dispatch`, and flattened forms like `cir.try_call`, `cir.begin_cleanup`, and dispatch blocks. Dependencies include exceptions enabled, `cir-opt -cir-flatten-cfg`, and LLVM/OGCG landingpad comparisons. Integration role: it validates that CIR preserves destructor execution on unwind and routes exceptions to typed and catch-all handlers correctly through both structured and flattened EH representations. Risk/study note: landingpad clause shape differs subtly between CIR-lowered LLVM and OGCG, so the comments are part of the specification here and useful when debugging EH lowering strategy.
