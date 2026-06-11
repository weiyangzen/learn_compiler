# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-staticvar.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-staticvar.cpp`
Purpose: compare static-local variable visibility with and without `-fvisibility-inlines-hidden`, and under hidden/protected TU visibility. Functions `func`, `inline_func`, `hidden_func`, `inline_hidden_func`, `default_func`, and `ExportedClass` methods show that static locals generally stay internal or preserve explicit/default class visibility rather than blindly inheriting hidden inline-function visibility. Good study file for “function visibility vs static local symbol visibility” separation.
