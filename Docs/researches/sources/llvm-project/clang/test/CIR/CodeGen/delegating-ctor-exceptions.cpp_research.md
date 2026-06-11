# Research: sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor-exceptions.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor-exceptions.cpp`
Targets delegating-constructor EH cleanup with a non-trivial destructor and exceptions enabled, and documents a current CIR NYI path (`emitDelegatingCXXConstructorCall: exception`). The checked IR shows the intended model: delegated ctor call first, then `mayThrow()` inside a cleanup scope that destroys `HasDtor` on unwind; risk is explicitly known and front-and-center.
