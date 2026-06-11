# Research: sources/llvm-project/clang/test/CIR/CodeGen/cxx-special-member-attr.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-special-member-attr.cpp`
Validates CIR `special_member<...>` annotations for trivial and non-trivial copy/move/default ctor, assignment, and dtor cases. `Flub` exercises trivial inline-copy paths (`cir.copy` and module-level trivial assignment decls), while `Foo` checks that emitted functions are tagged correctly; the risk is misclassification between inlined trivial operations and explicit special-member emission.
