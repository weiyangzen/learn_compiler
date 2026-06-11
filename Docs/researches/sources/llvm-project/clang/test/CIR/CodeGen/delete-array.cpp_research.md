# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete-array.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array.cpp`
General `delete[]` coverage for trivial arrays, class-specific unsized/sized delete overloads, and arrays with element destructors. The file’s integration role is to show how pre-lowering `cir.delete_array` metadata turns into either direct delete calls or cookie+loop+size computation; main risks are operator-selection correctness and cookie/size math.
