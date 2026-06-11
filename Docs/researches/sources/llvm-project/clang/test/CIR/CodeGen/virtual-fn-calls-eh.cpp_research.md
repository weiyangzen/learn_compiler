# Research: sources/llvm-project/clang/test/CIR/CodeGen/virtual-fn-calls-eh.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-fn-calls-eh.cpp`
Purpose: validates virtual member call lowering when the call is inside a cleanup scope and exceptions are enabled (`-fcxx-exceptions -fexceptions`).

Important symbols/configuration: `struct B { ~B(); virtual void f(char); };` and `call_virtual_fn_in_cleanup_scope()`. The file checks raw CIR cleanup regions, flattened CIR CFG via `cir-opt --cir-flatten-cfg`, CIR `try_call`/EH tokens/cleanup tokens, and final LLVM `invoke` + `landingpad` lowering.

Dependencies/integration role: integrates CIR exception modeling with destructor cleanup emission and virtual call sites. It ensures the same source statement produces normal destruction on the fallthrough path and destruction plus `resume` on the unwind path.

Risks: EH CFG shape is sensitive to optimizer and lowering refactors. The flattened CIR form is particularly valuable but brittle because block structure, token threading, and cleanup boundaries are all explicit in checks.

Study notes: the direct CIR expectation still shows a source-like `cir.cleanup.scope`; the `CIR-FLAT` block is the most useful one for understanding actual control-flow lowering. Compare this file with the non-EH sibling `virtual-function-calls.cpp` to separate plain cleanup lowering from unwind-aware lowering.
