# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-template-parameters.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-template-parameters.cpp`
Exercises ptrauth qualification through template parameters and template non-type arguments used inside `__ptrauth(...)`. `G<T>` rejects double-qualification, `Indirect<T>` records instantiation notes, and `TemplateParameters<K,A,D>` checks that only accepted constant-expression forms are allowed in ptrauth arguments. Integration role is template substitution and attribute argument validation; the main risk is that future loosening of constant-expression rules will require updating both expectations and comments.
