# Research: sources/llvm-project/clang/test/CodeGenCXX/2003-11-27-MultipleInheritanceThunk.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-27-MultipleInheritanceThunk.cpp`
Compilation-only regression for a multiple-inheritance override taking a by-value `CallSite`, historically sensitive to thunk generation. Integration role is virtual dispatch + MI thunk emission without explicit IR matching.
