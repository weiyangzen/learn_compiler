# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Simple.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Simple.h`
Purpose: primary public ObjC umbrella-like header for the `Simple` framework test input. Important symbols are forward declarations (`FooBar`, `FooProtocol`, `ForwardProcotol`), exported globals `publicGlobalVariable` and weak `weakPublicGlobalVariable`, classes `Simple`, `Base`, `SubClass`, protocols `BaseProtocol`, `FooProtocol`, `BarProtocol`, class `FooClass`, and category `FooClass (Test)` conforming to the forward-declared protocol. Study note: this mixes weak globals, protocol inheritance, forward-declared protocol conformance, and `objc_exception` class metadata, all relevant to API extraction.
