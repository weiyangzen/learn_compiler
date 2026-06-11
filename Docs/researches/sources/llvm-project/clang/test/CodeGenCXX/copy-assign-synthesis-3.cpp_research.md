# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-3.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-3.cpp`
Non-crash regression for synthesized assignment when subobjects themselves have awkward assignment forms (`A& operator=(A&)`, `void B::operator=(B)`). Key type is `C`; study note: the file is about selecting a valid synthesized path, not checking detailed IR.
