# Research: sources/llvm-project/clang/test/DebugInfo/CXX/thunk-msabi.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/thunk-msabi.cpp`
Verifies an MS ABI constructor thunk with a default argument allocation gets a distinct artificial `DISubprogram` and line-0 call-site location on the delegated ctor call. This is compiler-generated helper coverage, where missing locations are common.
