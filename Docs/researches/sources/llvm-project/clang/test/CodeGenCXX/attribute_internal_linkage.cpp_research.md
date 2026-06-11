# Research: sources/llvm-project/clang/test/CodeGenCXX/attribute_internal_linkage.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attribute_internal_linkage.cpp`
- Purpose: validates `internal_linkage` on functions, variables, class members, and whole classes.
- Important symbols/config: standalone `f/g`, class `A` member data/functions/ctor/dtor, class-level attributed `B`, and forward-declared attributed `C` all must emit internal symbols/globals.
- Dependencies/integration: linkage selection is applied through declarations, member synthesis, and class-scope propagation.
- Risks: constructor/destructor dual-symbol emission (`C1/C2`, `D1/D2`) makes this more than a simple function test. Study note: class-level `internal_linkage` affects all members, even when the class is only forward-declared with the attribute.
