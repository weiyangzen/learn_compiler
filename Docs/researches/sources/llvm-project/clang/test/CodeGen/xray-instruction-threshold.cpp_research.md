# Research: sources/llvm-project/clang/test/CodeGen/xray-instruction-threshold.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-instruction-threshold.cpp`
Basic regression verifying the global `-fxray-instruction-threshold=1` becomes a function attribute on ordinary functions but not on explicitly `xray_never_instrument` ones. Integration role is option-to-attribute lowering.
