# Research: sources/llvm-project/clang/test/CodeGen/call-graph-section.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/call-graph-section.cpp`
Purpose: C++ method-focused version of call-graph-section coverage for static member functions, non-static member functions, const methods, and diverse class parameter forms. Important symbols/configuration: `Cls1::receiver`, `Cls2::f1`..`f9`, stored function pointer member `fp`, and indirect calls through member-function pointers in `foo()`. Dependencies/integration: exercises member-function pointer lowering and metadata attachment under the experimental flag. Risks/study notes: `f3` and `f4` intentionally share the same generalized type ID, showing this metadata models ABI-level callable type, not source-level top-level const distinctions on by-value parameters.
