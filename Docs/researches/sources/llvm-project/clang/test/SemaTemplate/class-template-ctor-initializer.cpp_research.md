# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-ctor-initializer.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-ctor-initializer.cpp`
Covers base-class constructor initializers in class templates, including dependent base names, typedef aliases to bases, and clear diagnostics for invalid/non-base initializers. `B`, `B1`, `TmplC`, `TmplD`, `PR7259::Derived`, `NonDependentError`, and `UnresolvedUsing` together test both successful and failing constructor-initializer resolution. Integration role is constructor-initializer Sema under template dependence; risk is deferring nondependent errors too long or misbinding dependent base names.
