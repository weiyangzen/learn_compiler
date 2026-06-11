# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-generic-lambdas.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-generic-lambdas.cpp`
Regression ensuring capturing an object with a custom copy ctor into a generic lambda instantiates and emits that copy ctor. Key symbols are `custom_copy_ctor<void>` and `pr22354()`; the risk is generic-lambda capture lowering treating a nontrivial copy as trivial.
