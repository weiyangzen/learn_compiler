# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-member-pointers.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-member-pointers.cpp`
Extensive Microsoft member-pointer ABI suite covering layout of data/function member pointers across single/multiple/virtual/unspecified inheritance, constant emission, null representations, conversions, calls, comparisons, template interactions, incomplete types, container-of style offset extraction, and pragma-driven inheritance models. The many namespaces (`pr37399`, `CastParam`, `Test1`–`Test4`, `pr23878`, etc.) make this effectively the reference test for MS member-pointer lowering; the main risks are representation mismatches across inheritance models, null encoding changes, and incorrect `this`/vbtable adjustment logic.
