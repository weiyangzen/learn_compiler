# Research: sources/llvm-project/clang/test/CodeGenCXX/derived-to-virtual-base-class-calls-final.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/derived-to-virtual-base-class-calls-final.cpp`
Purpose: ensures casting a `final` object to a virtual base can be devirtualized without loading a vbptr/vtable for the adjustment. Important symbols are `C`, `D final : virtual C`, and `B& f(D&)`; check specifically forbids a load-based virtual adjustment. Risk: depends on Clang proving the final type statically.
