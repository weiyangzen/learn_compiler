# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-alias.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-alias.cpp`
Purpose: verifies constructor/destructor aliases still carry `dllexport` on Windows GNU with constructor aliases enabled. Important symbols are `A::A`, `A::~A`, and alias symbols `_ZN1AC1Ev` / `_ZN1AD1Ev`. Risk: export attributes must propagate through alias emission, not just the aliasee.
