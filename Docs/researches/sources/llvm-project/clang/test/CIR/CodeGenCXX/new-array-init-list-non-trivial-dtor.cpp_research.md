# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/new-array-init-list-non-trivial-dtor.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/new-array-init-list-non-trivial-dtor.cpp`
Purpose: exception-handling test for `new[]` with initializer lists when element type `Throws` has a non-trivial destructor, covering exact-bound and partially-filled arrays. Important symbols are the `arrayinit.endOfInit` tracking slot, `cir.cleanup.scope` irregular cleanup, reverse destructor loops, and the contrast between CIR’s single cleanup scope and classic codegen’s separate init-list/loop landing pads in the partial case; dependencies are `-fexceptions -fcxx-exceptions`, `operator new[]/delete[]`, ctor/dtor invokes, and landingpad lowering. Integration role: documents CIR’s EH strategy for partially initialized arrays; risk/study note: the central invariant is that `endOfInit` must always point just past the constructed prefix, especially when transitioning from explicit initializers into the default-construction loop.
