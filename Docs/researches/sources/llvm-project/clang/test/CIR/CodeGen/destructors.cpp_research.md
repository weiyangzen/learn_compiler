# Research: sources/llvm-project/clang/test/CIR/CodeGen/destructors.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/destructors.cpp`
Tests D1/D2 destructor emission for out-of-line destructors, suppression of an inline destructor that is never odr-used, and reverse destruction of array elements. Important symbols are `out_of_line_destructor`, `inline_destructor`, and `array_element`; the main risk is over-emission of unused inline dtors or incorrect reverse-order cleanup generation.
