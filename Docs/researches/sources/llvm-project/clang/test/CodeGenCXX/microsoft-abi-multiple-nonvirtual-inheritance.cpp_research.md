# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-multiple-nonvirtual-inheritance.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-multiple-nonvirtual-inheritance.cpp`
Exercises multiple nonvirtual inheritance on i386 Windows: virtual dispatch through left/right bases, overriding methods that receive adjusted `this`, vftable installation in constructors, and a destructor call case with asymmetric bases. The file’s integration role is to pin caller-side versus callee-side `this` adjustment rules and constructor vftable layout; risk is misadjustment for right-base overrides or wrong vfptr store order.
