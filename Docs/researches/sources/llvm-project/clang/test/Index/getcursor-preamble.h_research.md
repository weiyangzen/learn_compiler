# Research: sources/llvm-project/clang/test/Index/getcursor-preamble.h

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/getcursor-preamble.h`
Objective-C interface fixture with nested record state: interface `I`, embedded `struct AA`, ivars `aa` and `var`, and method `foo`. The file itself has no run lines here, so its visible role is as a reusable preamble/header input for other get-cursor tests. Study note: nested C records inside ObjC interfaces are a common ownership/location edge case.
