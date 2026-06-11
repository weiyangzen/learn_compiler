# Research: sources/llvm-project/clang/test/DebugInfo/CXX/objname.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/objname.cpp`
End-to-end Windows object-file test for `S_OBJNAME` path emission across relative/absolute input and output names, `-working-dir`, `-fdebug-compilation-dir`, `/FA`, and `-save-temps`, using `clang_cl` and `llvm-pdbutil`. It is binary-tooling relevant rather than IR-centric; the risk is embedding the wrong object path in PDB/asm records.
