# Research: sources/llvm-project/clang/test/CodeGenCXX/conversion-operator-base.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/conversion-operator-base.cpp`
Tiny non-crash test that `switch(B())` can use inherited `A::operator int()`. The integration point is semantic conversion lookup flowing cleanly into CodeGen; the risk is a crash or missed conversion in a base-subobject path.
