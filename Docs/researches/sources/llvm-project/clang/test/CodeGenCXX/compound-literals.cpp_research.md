# Research: sources/llvm-project/clang/test/CodeGenCXX/compound-literals.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/compound-literals.cpp`
Regression file for GCC compound literals in C++: local temporaries, reference binding to compound arrays, global lifetime extension for constant arrays, dynamic global initializers with pointer arithmetic, union compound literals, and lambda-local compound literals. Key symbols are `f`, `g`, globals `p/q/r/PR21912_*`, and `computed_with_lambda`; the main risk is misclassifying lifetime/constant-init versus dynamic-init for these GNU-extension objects.
