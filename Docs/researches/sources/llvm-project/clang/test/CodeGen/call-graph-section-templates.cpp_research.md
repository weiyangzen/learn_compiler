# Research: sources/llvm-project/clang/test/CodeGen/call-graph-section-templates.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/call-graph-section-templates.cpp`
Purpose: exercises call-graph-section metadata for C++ template instantiations, both on emitted function definitions and on indirect callsites through function pointers and member-function pointers. Important symbols/configuration: `Cls2<T>` methods `f1`..`f6`, template function `T_func`, concrete instantiation `Cls2<Cls1>`, and metadata strings generalized from mangled function types. Dependencies/integration: depends on template instantiation, pointer-to-member lowering, and `!type`/`!callee_type` attachment under the experimental flag. Risks/study notes: a good reference for how instantiated parameter forms (`T`, `T*`, `const T*`, refs) are encoded into generalized type identifiers.
