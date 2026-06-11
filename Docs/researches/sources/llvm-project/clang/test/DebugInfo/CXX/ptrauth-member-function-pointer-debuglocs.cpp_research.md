# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ptrauth-member-function-pointer-debuglocs.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptrauth-member-function-pointer-debuglocs.cpp`
Ensures ptrauth-generated `*_vfpthunk_` functions get a valid `DISubprogram` marked artificial/thunk and a line-0 call-site `DILocation` on the authenticated tail call. It integrates arm64 pointer-auth lowering with debug locations; the main risk is missing `!dbg` on compiler-generated control-flow helpers.
