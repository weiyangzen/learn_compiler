# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/zero_init_bases.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/zero_init_bases.cpp`
Purpose: tests zero-initialized globals for plain inherited aggregates and a virtually inherited class requiring constructor-based setup. Important symbols are record layouts for `Base1`, `Base2`, `Inherits`, `VirtualInherits`, global `I`, constant-initialized `I2`, and `VI`’s before/after transformation from inline ctor global to zero global plus `__cxx_global_var_init`; dependencies are record layout, zero-initialization rules, and C++ global constructor lowering. Integration role: checks that CIR can represent both pure data zero-init and zero-init followed by runtime construction; risk/study note: virtual inheritance means zero bytes alone are not the full semantic initialization, so constructor emission must survive the lowering pass.
