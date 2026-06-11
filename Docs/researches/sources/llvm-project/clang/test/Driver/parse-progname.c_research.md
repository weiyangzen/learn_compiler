# Research: sources/llvm-project/clang/test/Driver/parse-progname.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/parse-progname.c`
Verifies driver mode and inferred target selection from executable basename/symlink name. It covers C++ mode (`clang++`, `c++`, suffixed variants), clang-cl mode (`cl`, `clang-cl`), preprocessor mode (`cpp`), a negative `cl-clang` case, and target inference from `arm-linux-gnueabi-clang`; dependencies are symlink creation and non-Windows semantics. Integration role is central to argv-less mode selection, and risk is naming-pattern churn because exact basename parsing rules are encoded here.
