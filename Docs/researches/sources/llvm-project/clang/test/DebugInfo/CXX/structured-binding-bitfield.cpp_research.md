# Research: sources/llvm-project/clang/test/DebugInfo/CXX/structured-binding-bitfield.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/structured-binding-bitfield.cpp`
Extensive structured-binding coverage for bitfields (`S0`..`S15`), verifying `dbg_declare` uses `DIExpression` bit extraction with correct signedness, offsets, widths, packing, and CV qualifiers. This is an ABI/layout-sensitive debugger test for decomposition variables, and the most useful study angle is how `DW_OP_LLVM_extract_bits_*` changes across field layouts.
